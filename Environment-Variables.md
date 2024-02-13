## Authentication and Authorization

| env()                                           | type     | config()                                        |
|-------------------------------------------------|----------|-------------------------------------------------|
| `PLAYGROUND_MATRIX_RESOURCE_MIDDLEWARE_DEFAULT` | `string` | `playground-matrix-resource.middleware.default` |
| `PLAYGROUND_MATRIX_RESOURCE_MIDDLEWARE_ADMIN`   | `string` | `playground-matrix-resource.middleware.admin`   |
| `PLAYGROUND_MATRIX_RESOURCE_MIDDLEWARE_USER`    | `string` | `playground-matrix-resource.middleware.user`    |
| `PLAYGROUND_MATRIX_RESOURCE_MIDDLEWARE_PUBLIC`  | `string` | `playground-matrix-resource.middleware.public`  |
| `PLAYGROUND_MATRIX_RESOURCE_POLICY_NAMESPACE`   | `string` | `playground-matrix-resource.policy_namespace`   |

If you do not want to use the flexible policies available in Playground, you may publish the routes to your base application and customize them and the middleware.

The default middleware is set in [config/playground-matrix-resource.php](config/playground-matrix-resource.php) (may also be published): `auth:sanctum,web`

If you wish to use your own policies, copy from [src/Policies](/gammamatrix/playground-matrix-resource/tree/develop/src/Policies).

## Loading

| env()                                      | type   | config()                                   |
|--------------------------------------------|--------|--------------------------------------------|
| `PLAYGROUND_MATRIX_RESOURCE_LOAD_POLICIES` | `bool` | `playground-matrix-resource.load.policies` |
| `PLAYGROUND_MATRIX_RESOURCE_LOAD_ROUTES`   | `bool` | `playground-matrix-resource.load.routes`   |
| `PLAYGROUND_MATRIX_RESOURCE_LOAD_VIEWS`    | `bool` | `playground-matrix-resource.load.views`    |


### Routes

See the matrix routes: [routes](/gammamatrix/playground-matrix-resource/tree/develop/routes)

| env()                                          | type   | config()                                       |
|------------------------------------------------|--------|------------------------------------------------|
| `PLAYGROUND_MATRIX_RESOURCE_ROUTES_MATRIX`     | `bool` | `playground-matrix-resource.routes.matrix`     |
| `PLAYGROUND_MATRIX_RESOURCE_ROUTES_BOARDS`     | `bool` | `playground-matrix-resource.routes.backlogs`   |
| `PLAYGROUND_MATRIX_RESOURCE_ROUTES_EPICS`      | `bool` | `playground-matrix-resource.routes.boards`     |
| `PLAYGROUND_MATRIX_RESOURCE_ROUTES_FLOWS`      | `bool` | `playground-matrix-resource.routes.epics`      |
| `PLAYGROUND_MATRIX_RESOURCE_ROUTES_MILESTONES` | `bool` | `playground-matrix-resource.routes.milestones` |
| `PLAYGROUND_MATRIX_RESOURCE_ROUTES_NOTES`      | `bool` | `playground-matrix-resource.routes.notes`      |
| `PLAYGROUND_MATRIX_RESOURCE_ROUTES_PROJECTS`   | `bool` | `playground-matrix-resource.routes.projects`   |
| `PLAYGROUND_MATRIX_RESOURCE_ROUTES_RELEASES`   | `bool` | `playground-matrix-resource.routes.releases`   |
| `PLAYGROUND_MATRIX_RESOURCE_ROUTES_ROADMAPS`   | `bool` | `playground-matrix-resource.routes.roadmaps`   |
| `PLAYGROUND_MATRIX_RESOURCE_ROUTES_SOURCES`    | `bool` | `playground-matrix-resource.routes.sources`    |
| `PLAYGROUND_MATRIX_RESOURCE_ROUTES_SPRINTS`    | `bool` | `playground-matrix-resource.routes.sprints`    |
| `PLAYGROUND_MATRIX_RESOURCE_ROUTES_TAGS`       | `bool` | `playground-matrix-resource.routes.tags`       |
| `PLAYGROUND_MATRIX_RESOURCE_ROUTES_TEAMS`      | `bool` | `playground-matrix-resource.routes.teams`      |
| `PLAYGROUND_MATRIX_RESOURCE_ROUTES_TICKETS`    | `bool` | `playground-matrix-resource.routes.tickets`    |
| `PLAYGROUND_MATRIX_RESOURCE_ROUTES_VERSIONS`   | `bool` | `playground-matrix-resource.routes.versions`   |

## Sitemap

| env()                                       | type     | config()                                    |
|---------------------------------------------|----------|---------------------------------------------|
| `PLAYGROUND_MATRIX_RESOURCE_SITEMAP_ENABLE` | `bool`   | `playground-matrix-resource.sitemap.enable` |
| `PLAYGROUND_MATRIX_RESOURCE_SITEMAP_GUEST`  | `bool`   | `playground-matrix-resource.sitemap.guest`  |
| `PLAYGROUND_MATRIX_RESOURCE_SITEMAP_USER`   | `bool`   | `playground-matrix-resource.sitemap.user`   |
| `PLAYGROUND_MATRIX_RESOURCE_SITEMAP_VIEW`   | `string` | `playground-matrix-resource.sitemap.view`   |

## UI

| env()                               | type     | config()                            |
|-------------------------------------|----------|-------------------------------------|
| `PLAYGROUND_MATRIX_RESOURCE_LAYOUT` | `string` | `playground-matrix-resource.layout` |
| `PLAYGROUND_MATRIX_RESOURCE_VIEW`   | `string` | `playground-matrix-resource.view`   |
