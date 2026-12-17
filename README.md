<img alt="dhi-banner" src="https://github.com/user-attachments/assets/fc0ca203-3f25-4ae5-aa8e-e3918bbcc31f" />

# Docker Hardened Images - Terraform Provider

The official Terraform provider for [Docker Hardened Images (DHI)](https://www.docker.com/products/hardened-images/) — manage mirrors, customizations, and catalog lookups using infrastructure as code.

## 🚀 Quick Start

```hcl
terraform {
  required_providers {
    dhi = {
      source  = "docker-hardened-images/dhi"
      version = "~> 0.1"
    }
  }
}

provider "dhi" {
  organization = "my-org"
}
```

### Authentication

The provider authenticates via Docker Hub credentials, which are exchanged for a bearer token.

| Setting | Provider Attribute | Environment Variable |
|---------|-------------------|---------------------|
| Docker Hub Username | `docker_hub_username` | `DOCKER_USERNAME` |
| Docker Hub Password/PAT | `docker_hub_password` | `DOCKER_PASSWORD` |
| Organization | `organization` | `DHI_ORG` |

```bash
export DOCKER_USERNAME="your-username"
export DOCKER_PASSWORD="your-pat"
export DHI_ORG="your-org"
```

## 📁 Resources & Data Sources

### Resources

| Resource | Description |
|----------|-------------|
| `dhi_customization` | Manage image customizations of one or several tag definitions, and Helm chart customizations of one (full CRUD + import) |
| `dhi_mirror` | Manage mirrored repository configurations |

### Data Sources

| Data Source | Description |
|-------------|-------------|
| `dhi_catalog_repository` | Look up a single DHI catalog repository by name |
| `dhi_catalog_repositories` | List all DHI catalog repositories with optional type filter |
| `dhi_mirrors` | List all mirrored repositories for the organization |

## 📖 Usage Examples

### Mirror a Repository

```hcl
resource "dhi_mirror" "golang" {
  source_namespace   = "dhi"
  source_name        = "golang"
  destination_name   = "dhi-golang"
  create_destination = true
}
```

`destination_namespace` defaults to the provider's `organization` if omitted.

### Discover Tag Definitions

```hcl
data "dhi_catalog_repository" "golang" {
  name = "golang"
}

output "tag_definitions" {
  value = {
    for td in data.dhi_catalog_repository.golang.tag_definitions :
    td.id => td.display_name
  }
}
```

### Create an Image Customization

A customization is built on a tag definition and inherits its settings. Leave a field out to keep following the tag definition, including later changes to it. Set a field to override it. See [Inheritance and overriding](#inheritance-and-overriding) for how each field combines with the inherited value.

Only set a field when you want to override it. The example below sets every field that can be set. In your own configuration, keep only the ones you want to override.

```hcl
locals {
  dev_tag = one([
    for td in data.dhi_catalog_repository.golang.tag_definitions :
    td if contains(td.tag_names, "1-dev")
  ])
}

resource "dhi_customization" "golang" {
  # ---- Required. Not inherited. ----
  name              = "custom"
  source            = "dhi/golang"
  destination       = dhi_mirror.golang.destination_name # an existing repository
  tag_definition_id = local.dev_tag.id

  # Required for image customizations. Use platforms the tag definition supports,
  # for example "linux/amd64" and "linux/arm64".
  platforms = ["linux/amd64", "linux/arm64"]

  # ---- Optional. Leave out what you do not want to override. ----

  # Inherited if left out. Setting it overrides the default compression: "GZIP" or "ZSTD".
  compression = "ZSTD"

  # Inherited if left out. Setting a key overrides the inherited key with the same name;
  # the other inherited keys are kept.
  environment = {
    APP_ENV = "production"
  }
  labels = {
    "org.opencontainers.image.vendor" = "Acme Corp"
  }
  annotations = {
    "com.example.team" = "platform-engineering"
  }

  # Inherited if left out. Setting it replaces the inherited list entirely, so include any
  # inherited arguments you still want.
  entrypoint = ["/usr/local/bin/go"]
  cmd        = ["version"]

  # Inherited if left out. Setting it overrides the inherited working directory.
  working_directory = "/app"

  # Inherited if left out. Each field you set overrides the inherited one, and the fields
  # you leave out are still inherited. Setting user or group replaces the whole inherited
  # list instead of adding to it, so include the inherited users and groups you still want.
  accounts {
    run_as           = "nonroot"
    create_root_user = false

    user {
      name = "nonroot"
      uid  = 65532
      gid  = 65532 # optional
    }

    group {
      name    = "nonroot"
      gid     = 65532
      members = ["nonroot"] # optional
    }
  }

  # Additional packages and artifacts. Inherited if left out.
  contents {
    packages = ["curl", "git", "jq"]

    artifact {
      reference = "docker.io/acme/tools:1.0"
      includes  = ["usr/bin"] # optional
      excludes  = ["etc/ssl"] # optional
    }
  }

  # Optional files to add to the image.
  # Every field of a file is required.
  file {
    path    = "/etc/app/config.yaml"
    content = "debug: false\n"
    mode    = "0644"
    uid     = 1000
    gid     = 1000
  }

  symlink {
    path   = "/usr/local/bin/app"
    source = "/opt/app/bin/app"
    uid    = 1000 # optional
    gid    = 1000 # optional
  }
}
```

`destination` without a `/` is automatically prefixed with the provider's `organization`. Changing `name`, `source`, `destination` or `tag_definition_id` replaces the customization. See [docs/resources/customization.md](docs/resources/customization.md) for the full schema, including `file`, `symlink` and Helm chart customizations.

#### Helm chart customizations

A Helm chart customization needs no `platforms` or image fields. Instead it lists every variable of the chart in a `variable_mapping` block, and points each at one of:

```hcl
resource "dhi_customization" "redis_chart" {
  name              = "Redis chart"
  source            = "dhi/redis-chart"
  destination       = "dhi-redis-chart"
  tag_definition_id = "redis-chart/23"

  # dhi.io (free images): only the variable name
  variable_mapping {
    variable_name = "BASH_REFERENCE"
  }

  # Another tag definition of a mirrored image
  variable_mapping {
    variable_name     = "REDIS_REFERENCE"
    repository        = "dhi-redis"
    tag_definition_id = "redis/debian-13/8-dev"
  }

  # A customization of a mirrored image
  variable_mapping {
    variable_name    = "KUBECTL_REFERENCE"
    repository       = "dhi-kubectl"
    customization_id = "cz_10xsiwpln892u"
  }

  variable_mapping {
    variable_name = "REDIS_EXPORTER_REFERENCE"
  }
}
```

Sub-charts can't point at a tag definition, only at a customization or dhi.io. Don't change the variable names. `terraform import` shows the variables of an existing customization. The `reference_mapping` block is deprecated: it can't be used to create a customization and a customization that uses it can't be converted, but one that already uses it can still be updated. See [examples/resources/dhi_customization_helm_chart](examples/resources/dhi_customization_helm_chart/main.tf) for a complete example.

#### Inheritance and overriding

| Field | When you set it |
|-------|-----------------|
| `compression`, `entrypoint`, `cmd`, `working_directory` | Replaces the inherited value. |
| `environment`, `labels`, `annotations` | Merged by key: a key you set overrides the inherited key with the same name, other inherited keys are kept. |
| `accounts` | Each of `run_as` and `create_root_user` you set overrides the inherited one. Any `user` or `group` block replaces the inherited users or groups instead of adding to them. |
| `contents` | Additional packages and artifacts. Leave the block out to inherit. |
| `platforms` | Required: at least one platform. |

Removing a field from your configuration goes back to inheriting.

### Import a Customization

```bash
terraform import dhi_customization.golang <customization-id>
```

Import records only what the customization overrides. Anything it inherits is `null` in state, so write only the overridden fields in your configuration. Run `terraform plan` after the import: it should show no changes.

### Customize several tag definitions at once

A customization can have several targets, so you don't need one `dhi_customization` per tag definition. Give each target its own `target` block with a `source`, `destination` and `tag_definition_id`:

```hcl
resource "dhi_customization" "golang" {
  name      = "golang"
  platforms = ["linux/amd64", "linux/arm64"]

  target {
    source            = "dhi/golang"
    destination       = "my-org/dhi-golang"
    tag_definition_id = "golang/alpine-3.23/1.26"
  }

  target {
    source            = "dhi/golang"
    destination       = "my-org/dhi-golang"
    tag_definition_id = "golang/alpine-3.23/1.26-dev"
  }

  compression = "ZSTD"
  environment = { APP_ENV = "production" }
}
```

A single `target` block is the same as setting `source`, `destination` and `tag_definition_id`. Adding or removing a `target` block changes the number of targets and updates the customization in place. Going from one target to several, or back, can change the customization's `id`. The two ways of setting a target can't be combined in one resource, and the `source`, `destination` and `tag_definition_id` form keeps working.

The sources of all targets must be image repositories, or one Helm chart. A Helm chart customization has exactly one target, and you can't mix image and Helm chart targets. `variable_mapping` goes next to a single `target` block just as it does next to `source`, `destination` and `tag_definition_id`. What differs with several targets:

- **No `accounts`, `entrypoint`, `cmd` or `working_directory`.** They can only be set with one target.
- **Each target's `source` and `destination` are `namespace/name`.** A bare name isn't accepted in a `target` block.
- **The targets must be compatible.** They need the same destination namespace and the same distribution (for example all alpine-3.23).
- **`tag_suffix` and `latest_build` are null.**

See [examples/resources/dhi_customization_several_targets](examples/resources/dhi_customization_several_targets/main.tf) for a complete example.

Import it by its id, then run `terraform plan`. A customization with several targets is imported with `target` blocks, and one with a single target with `source`, `destination` and `tag_definition_id`. A customization that is one of the targets of another can't be managed on its own, so importing it fails. Import the customization it belongs to instead.

## 📄 License

Docker's provider code and distributed binaries are licensed under the [Apache License, Version 2.0](LICENSE).

Third-party open-source libraries compiled into the provider binaries remain subject to their respective licenses and copyright notices. Full license texts, copyright attributions, upstream notices, and exact upstream source links (including MPL-2.0 components) are packaged in `THIRD_PARTY_NOTICES.md` inside each release ZIP archive.

### Service Terms

The Apache License 2.0 applies only to the Terraform provider code and binaries and does not grant rights to Docker services. Accessing Docker Hub, Docker Scout, and Docker Hardened Images (including mirroring and customization) requires the applicable Docker subscription, entitlements, and credentials, and is governed by your applicable Docker agreement and terms of service rather than the provider license.

## 📬 Contact

For questions about the Terraform provider or Docker Hardened Images:
- Documentation: [Docker Hardened Images](https://www.docker.com/products/hardened-images/)

---

**Docker Hardened Images** — Building secure containers, together.
