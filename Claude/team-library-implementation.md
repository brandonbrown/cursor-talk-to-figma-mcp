# Team Library Access Implementation Guide

## Overview

Team library access was implemented using **Figma's REST API** (not the plugin API) because team components require external API calls with authentication tokens. This guide documents the complete implementation for developers who need to understand or replicate this functionality.

## Architecture

The team library integration consists of three main components:

1. **Plugin Manifest Configuration** - Permissions and network access
2. **MCP Server Tools** - REST API integration and response handling  
3. **Authentication System** - Personal access token management

## 1. Plugin Manifest Configuration

**File:** `src/cursor_mcp_plugin/manifest.json`

```json
{
  "permissions": ["teamlibrary"],
  "networkAccess": {
    "allowedDomains": [
      "https://api.figma.com"
    ]
  },
  "documentAccess": "current-page"
}
```

### Key Requirements:

- **`"teamlibrary"`** - Enables access to team resources and components
- **`"https://api.figma.com"`** - Required in `allowedDomains` for REST API calls
- **`documentAccess: "current-page"`** - Needed for creating component instances in the design

## 2. MCP Server Tools Implementation

**Location:** `src/talk_to_figma_mcp/server.ts` (lines 1500-1648)

Two complementary tools were implemented to handle different use cases:

### A. `get_team_components` - Basic Team Component Retrieval

**Purpose:** General-purpose tool for retrieving team components with optional filtering.

```typescript
server.tool(
  "get_team_components",
  "Get components from a team library using Figma REST API",
  {
    teamId: z.string().describe("The ID of the team to get components from"),
    figmaToken: z.string().describe("Figma personal access token for authentication"),
    componentName: z.string().optional().describe("Optional filter to search for specific component by name (case-insensitive partial match)"),
    limit: z.number().optional().default(50).describe("Maximum number of components to return (default: 50)")
  },
  async ({ teamId, figmaToken, componentName, limit }: any) => {
    try {
      const response = await fetch(`https://api.figma.com/v1/teams/${teamId}/components`, {
        method: 'GET',
        headers: {
          'X-FIGMA-TOKEN': figmaToken,
          'Content-Type': 'application/json',
        },
      });

      if (!response.ok) {
        throw new Error(`Figma API error: ${response.status} ${response.statusText}`);
      }

      const data = await response.json() as any;
      let components = data.meta?.components || [];
      
      // Filter by component name if provided
      if (componentName) {
        const searchTerm = componentName.toLowerCase();
        components = components.filter((component: any) => 
          component.name?.toLowerCase().includes(searchTerm) ||
          component.description?.toLowerCase().includes(searchTerm)
        );
      }
      
      // Limit results to prevent token overflow
      const limitedComponents = components.slice(0, limit || 50);
      
      return {
        content: [{
          type: "text",
          text: componentName 
            ? `Found ${limitedComponents.length} components matching "${componentName}" (showing first ${limit || 50}):\n${JSON.stringify(limitedComponents, null, 2)}`
            : `Found ${limitedComponents.length} team components (showing first ${limit || 50}):\n${JSON.stringify(limitedComponents, null, 2)}`,
        }],
      };
    } catch (error) {
      return {
        content: [{
          type: "text",
          text: `Error getting team components: ${error instanceof Error ? error.message : String(error)}`,
        }],
      };
    }
  }
);
```

### B. `search_team_components` - Optimized Search for Large Design Systems

**Purpose:** High-performance search specifically designed for large team libraries with thousands of components.

```typescript
server.tool(
  "search_team_components",
  "Search for specific components in a team library by name - optimized for large design systems",
  {
    teamId: z.string().describe("The ID of the team to get components from"),
    figmaToken: z.string().describe("Figma personal access token for authentication"),
    componentName: z.string().describe("Name of the component to search for (e.g., 'button', 'input', 'card')"),
    exactMatch: z.boolean().optional().default(false).describe("If true, searches for exact name match; if false, searches for partial match (default: false)"),
    includeVariants: z.boolean().optional().default(true).describe("Whether to include component variants in results (default: true)")
  },
  async ({ teamId, figmaToken, componentName, exactMatch, includeVariants }: any) => {
    // Implementation includes:
    // - Smart filtering logic
    // - Relevance-based sorting
    // - Token-optimized response format
    // - Essential fields only output
  }
);
```

### Key Optimizations for Large Design Systems:

#### **Smart Filtering Logic:**
```javascript
const filteredComponents = allComponents.filter((component: any) => {
  const componentName = (component.name || '').toLowerCase();
  const componentDescription = (component.description || '').toLowerCase();
  
  if (exactMatch) {
    return componentName === searchTerm;
  } else {
    return componentName.includes(searchTerm) || 
           componentDescription.includes(searchTerm) ||
           // Remove special characters for fuzzy matching
           componentName.replace(/[^a-z0-9]/g, '').includes(searchTerm.replace(/[^a-z0-9]/g, ''));
  }
});
```

#### **Relevance-Based Sorting:**
```javascript
const sortedComponents = filteredComponents.sort((a: any, b: any) => {
  const aName = (a.name || '').toLowerCase();
  const bName = (b.name || '').toLowerCase();
  
  // Exact matches first
  if (aName === searchTerm && bName !== searchTerm) return -1;
  if (bName === searchTerm && aName !== searchTerm) return 1;
  
  // Then by name length (shorter names first for partial matches)
  return aName.length - bName.length;
});
```

#### **Token-Optimized Response:**
```javascript
// Return only essential fields to minimize token usage
const optimizedResults = sortedComponents.slice(0, 10).map((component: any) => ({
  key: component.key,                    // Required for insertion
  name: component.name,
  description: component.description,
  node_id: component.node_id,
  file_key: component.file_key,
  containing_frame: component.containing_frame,
  created_at: component.created_at,
  updated_at: component.updated_at
}));
```

## 3. Figma REST API Integration

### API Endpoint Used:
```
GET https://api.figma.com/v1/teams/{team_id}/components
```

### Request Headers:
```
X-FIGMA-TOKEN: {personal_access_token}
Content-Type: application/json
```

### Response Structure:
```json
{
  "error": false,
  "status": 200,
  "meta": {
    "components": [
      {
        "key": "d8b2e8f0123456789",           // Use this for component insertion
        "name": "Button/Primary/Large",      // Display name
        "description": "Primary action button for forms",
        "node_id": "1:23",                   // Node reference in source file
        "file_key": "abc123def456",          // Source file identifier
        "containing_frame": {
          "nodeId": "0:1",
          "name": "Page 1",
          "backgroundColor": "#FFFFFF"
        },
        "created_at": "2023-01-01T00:00:00.000Z",
        "updated_at": "2023-01-02T00:00:00.000Z"
      }
    ]
  }
}
```

## 4. Authentication Requirements

### For End Users:

1. **Team ID**: 
   - Found in Figma team URL: `https://www.figma.com/team/TEAM_ID_HERE/TeamName`
   - Example: If URL is `https://www.figma.com/team/123456789/MyTeam`, then `teamId = "123456789"`

2. **Personal Access Token**:
   - Generated in Figma: Account Settings → Personal Access Tokens
   - Format: `figd_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`
   - Must have access to the target team

### Security Considerations:

- **Tokens are NOT stored** by the plugin - passed per-request only
- **User responsibility** to manage token security
- **Team access required** - user must be team member or have appropriate permissions
- **Token scope** should be limited to necessary permissions

## 5. Component Insertion Workflow

### From Search to Canvas:

```javascript
// 1. Search for components
const searchResult = await search_team_components({
  teamId: "123456789",
  figmaToken: "figd_xxxx",
  componentName: "button"
});

// 2. Extract component key from results
const componentKey = searchResult.components[0].key; // e.g., "d8b2e8f0123456789"

// 3. Insert into canvas using existing MCP tool
await create_component_instance({
  componentKey: componentKey,  // NOT node_id - use the key field
  x: 100,
  y: 100
});
```

### Important Notes:

- **Use `component.key`** for insertion, NOT `node_id`
- **Component key** is the unique identifier for team library components
- **Insertion coordinates** are required (x, y position on canvas)

## 6. Error Handling & Troubleshooting

### Common Issues and Solutions:

#### **Authentication Errors:**
```javascript
// Error: 403 Forbidden
// Solution: Check token validity and team access permissions
if (!response.ok) {
  if (response.status === 403) {
    throw new Error('Access denied. Check your Figma token and team permissions.');
  }
  if (response.status === 401) {
    throw new Error('Invalid Figma token. Generate a new token in your Figma account settings.');
  }
}
```

#### **Rate Limiting:**
```javascript
// Error: 429 Too Many Requests
// Prevention: Built-in result limiting
const limitedComponents = components.slice(0, limit || 50);
```

#### **Large Library Performance:**
- **Problem**: Token overflow with thousands of components
- **Solution**: Use `search_team_components` with specific search terms
- **Fallback**: Implement result pagination if needed

#### **Team Access Issues:**
- **Problem**: User not team member
- **Solution**: Clear error messaging about team membership requirements
- **Debugging**: Test with team admin token first

## 7. Performance Optimizations

### Token Usage Reduction:

1. **Smart Filtering**: Filter before returning results to reduce response size
2. **Result Limiting**: Default 50 components, configurable up to reasonable limits
3. **Essential Fields Only**: Return only fields needed for insertion and display
4. **Search-Specific Tool**: Use `search_team_components` for targeted queries

### API Call Efficiency:

1. **Single Request**: One API call retrieves all components, then filter client-side
2. **Caching Considerations**: Results could be cached temporarily (not implemented)
3. **Batch Operations**: Multiple component insertions from single search

## 8. Developer Setup Checklist

### For implementing similar functionality:

- [ ] **Manifest Permissions**: Add `"teamlibrary"` to plugin manifest
- [ ] **Network Access**: Add `"https://api.figma.com"` to `allowedDomains`
- [ ] **Document Access**: Set appropriate `documentAccess` level
- [ ] **REST API Integration**: Implement fetch calls (not plugin API)
- [ ] **Authentication Handling**: Support personal access tokens
- [ ] **Result Filtering**: Add filtering/limiting for large design systems
- [ ] **Component Key Usage**: Use `component.key` for insertions, not `node_id`
- [ ] **Error Handling**: Implement comprehensive error handling for auth and access
- [ ] **Performance Optimization**: Add result limiting and smart filtering
- [ ] **User Documentation**: Provide clear instructions for token generation and team ID location

## 9. Testing and Validation

### Test Scenarios:

1. **Valid Team Access**: User with proper permissions and valid token
2. **Invalid Token**: Expired or malformed authentication token
3. **No Team Access**: User not member of target team
4. **Large Library**: Team with thousands of components
5. **Empty Results**: Search terms that match no components
6. **Network Issues**: API unavailability or timeout scenarios

### Validation Steps:

1. **Token Format**: Verify token starts with `figd_`
2. **Team ID Format**: Ensure numeric team ID
3. **API Response**: Validate response structure and error handling
4. **Component Insertion**: Test end-to-end workflow from search to canvas
5. **Performance**: Test with large team libraries (1000+ components)

## 10. Future Enhancements

### Potential Improvements:

1. **Caching Layer**: Implement temporary caching to reduce API calls
2. **Batch Insertion**: Support inserting multiple components simultaneously  
3. **Visual Preview**: Show component thumbnails in search results
4. **Token Management**: Secure token storage and refresh mechanisms
5. **Advanced Filtering**: Filter by component properties, tags, or file location
6. **Usage Analytics**: Track most-used components for better defaults

---

## Summary

This implementation provides robust, scalable access to Figma team libraries while optimizing for large design systems and efficient token usage. The dual-tool approach (general `get_team_components` and optimized `search_team_components`) ensures both flexibility and performance for different use cases.

The key insight is using Figma's REST API rather than the plugin API, which allows access to team-level resources with proper authentication. The optimization strategies implemented here make it viable even for enterprise design systems with thousands of components.