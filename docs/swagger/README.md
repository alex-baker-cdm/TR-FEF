# OpenAPI/Swagger Documentation

This directory contains OpenAPI 3.0 specifications for the APIs used in the Thomson Reuters Front End Framework (TR-FEF) repository.

## API Specifications

### DataGrid API (`datagrid-api.yaml`)

Defines the API for the FEFDataGrid component, an AngularJS directive that wraps DataTables.js for enterprise data grid functionality.

**Endpoints:**
- `GET /data/datacollection.json` - Retrieve grid data with column definitions and row data

**Features documented:**
- Column definitions with display properties (header, width, alignment, sorting)
- Dataset structure for row data
- Server-side sorting via query parameters

### Fruit API (`fruit-api.yaml`)

Defines the API for the ng-rosetta reference applications (fruit1x, fruit15, fruit20, fruit20-15).

**Endpoints:**
- `GET /app/fruit` - Retrieve all fruit items (in-memory-web-api)
- `GET /app/fruit/{id}` - Retrieve a specific fruit item by ID
- `GET /data/fruit-data.json` - Retrieve static fruit data file

**Features documented:**
- FruitItem schema with properties (id, common_name, species, region, url, image_url)
- Response wrappers for list and detail endpoints
- Error response handling

## Usage

### Viewing Documentation

You can view these OpenAPI specifications using:

1. **Swagger Editor**: Visit [editor.swagger.io](https://editor.swagger.io) and paste the YAML content
2. **Swagger UI**: Use a local Swagger UI instance or online viewer
3. **VS Code**: Install the OpenAPI extension for syntax highlighting and preview
4. **Redoc**: Use [redocly.github.io/redoc](https://redocly.github.io/redoc/) for a clean documentation view

### Generating Client Code

These specifications can be used with OpenAPI code generators to create client libraries:

```bash
# Using openapi-generator-cli
openapi-generator-cli generate -i fruit-api.yaml -g typescript-fetch -o ./generated/fruit-client

# Using swagger-codegen
swagger-codegen generate -i datagrid-api.yaml -l javascript -o ./generated/datagrid-client
```

### Validating Specifications

To validate the OpenAPI specifications:

```bash
# Using swagger-cli
swagger-cli validate fruit-api.yaml
swagger-cli validate datagrid-api.yaml

# Using spectral
spectral lint fruit-api.yaml
spectral lint datagrid-api.yaml
```

## Related Projects

- **FEFDataGrid**: AngularJS data grid component (`/FEFDataGrid`)
- **fruit1x**: Angular 1.x reference application (`/ng-rosetta/fruit1x`)
- **fruit15**: Angular 1.6 reference application (`/ng-rosetta/fruit15`)
- **fruit20**: Angular 4+ reference application (`/ng-rosetta/fruit20`)
- **fruit20-15**: Hybrid Angular/AngularJS application (`/ng-rosetta/fruit20-15`)

## License

This documentation is provided under the BSD License. See the project's LICENSE files for details.
