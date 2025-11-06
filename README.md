# Digital Ocean Create Tag

Creates a new tag in Digital Ocean using the Digital Ocean API. Tags are used to organize and manage resources like droplets, volumes, and databases.

## Usage

The action expects a JSON object with the tag configuration as input:

```json
{
  "api_token": "your-digital-ocean-api-token",
  "name": "production"
}
```

### Required Parameters

- `api_token`: Digital Ocean API token (required)
- `name`: Name of the tag to create (required)

Tag names must:
- Be lowercase alphanumeric characters and hyphens only
- Start with a letter or number
- Be between 1 and 255 characters long
- Be unique within your account

## Output

The action outputs a `DigitalOceanTag` object containing information about the created tag.

Example output:
```json
{
  "name": "production",
  "resources": {
    "count": 0,
    "last_tagged_uri": null,
    "droplets": {
      "count": 0,
      "last_tagged_uri": null
    },
    "images": {
      "count": 0,
      "last_tagged_uri": null
    },
    "volumes": {
      "count": 0,
      "last_tagged_uri": null
    },
    "volume_snapshots": {
      "count": 0,
      "last_tagged_uri": null
    },
    "databases": {
      "count": 0,
      "last_tagged_uri": null
    }
  }
}
```

### Output Fields

- `name`: The name of the created tag
- `resources`: Object containing resource counts and metadata for each resource type:
  - `count`: Total number of resources with this tag
  - `last_tagged_uri`: URI of the last resource tagged (if any)
  - `droplets`: Droplet-specific tag information
  - `images`: Image-specific tag information
  - `volumes`: Volume-specific tag information
  - `volume_snapshots`: Volume snapshot-specific tag information
  - `databases`: Database-specific tag information

## Example Use Cases

### Creating Environment Tags

```json
{
  "api_token": "your-token",
  "name": "production"
}
```

```json
{
  "api_token": "your-token",
  "name": "staging"
}
```

```json
{
  "api_token": "your-token",
  "name": "development"
}
```

### Creating Application Tags

```json
{
  "api_token": "your-token",
  "name": "web-server"
}
```

```json
{
  "api_token": "your-token",
  "name": "database"
}
```

## Features

- ✅ Creates tags in Digital Ocean via API
- ✅ Returns complete tag information including resource counts
- ✅ Tags can be applied to droplets, volumes, databases, and images
- ✅ Useful for organizing and managing resources
- ✅ Enables bulk operations on tagged resources

## Notes

- Tags are case-insensitive and will be converted to lowercase
- Once created, tags can be applied to resources when creating or updating them
- Tags can be used to filter and organize resources in the Digital Ocean control panel
- Tags support resource grouping for bulk operations like backups, snapshots, and deletions
- If a tag with the same name already exists, the API will return the existing tag information

