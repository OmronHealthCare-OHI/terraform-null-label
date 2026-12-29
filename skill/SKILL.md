---
name: omron-label
description: Names and tags AWS resources in Terraform by the OMRON Connect tagging convention. From a few inputs (namespace, region, stage, application) it makes one consistent id, such as vlt-us-dev-mobile-api, and a set of tags with ohi:application, ohi:owner and ohi:stack-name, and passes both on to other modules through its context. Use it when a Terraform configuration for OMRON Connect needs resource names or tags, when an OMRON module such as omron/lambda-service/aws asks for a context, or when reviewing names and tags. It creates no resources. Not for modules that take a CloudPosse context, such as luscii/ecs-service/aws, because the two contexts don't fit each other.
---

# Using the OMRON label module

It turns a few inputs into an `id` for names and `tags` for tags. A `context`
passes the inputs on, so a child label or another module only adds what differs.
The module creates nothing in AWS.

## Minimal example

```hcl
# One label for the whole configuration: where it runs and who owns it.
module "label" {
  source  = "registry.connectstudios.com/omron/label/null"
  version = "~> 1.1"

  namespace   = "vlt"       # the product
  region      = "us"        # the logical region, not the AWS region
  stage       = "dev"       # dev, qa, stg, prd or np
  aws_region  = "us-west-2" # only a tag
  application = "mobile"
  owner       = "mobile-circle"
}

# One label per resource: it adds its own name.
module "uploads_label" {
  source  = "registry.connectstudios.com/omron/label/null"
  version = "~> 1.1"

  context = module.label.context
  name    = "uploads"
}

resource "aws_sqs_queue" "uploads" {
  name = module.uploads_label.id # vlt-us-dev-mobile-uploads
  tags = module.uploads_label.tags
}
```

- `terraform init` needs a login to the registry:
  [on your own machine or in GitHub Actions](https://github.com/OmronHealthCare-OHI/terraform-credentials-registry#readme).
- If the repository runs Checkov, pin an exact version instead of the range above.
  With a range, Checkov skips the module without saying so.
- Needs Terraform 1.3 or later. It has no provider.

## How the id is made

`<namespace>-<region>-<stage>-<application>-<name>-<attributes>`

Parts that aren't set are left out. The id is lowercase, and everything except
letters, digits and hyphens is **removed**, not replaced: `My_Api.v2` becomes
`myapiv2`. So use hyphens in a name.

`module`, `owner` and `aws_region` are only tags. They are never in the id.

## Inputs that matter

All inputs are optional, but the label needs a `namespace`: its own, or one from
`context`. An input that isn't set, or is `null`, comes from `context`.

| Input | What to give |
|---|---|
| `context` | The `context` output of the label above this one |
| `namespace` | The product, such as `vlt` or `cnct` |
| `region` | The **logical** region: `us` for a US region, `eu` for `eu-central-1`, `uk` for `eu-west-2` |
| `stage` | `dev`, `qa`, `stg` or `prd`. `np` only for something that all non-production stages share |
| `aws_region` | The AWS region, such as `us-west-2` |
| `application` | The application, such as `mobile` |
| `module` | A part of the application, for the tags `ohi:module` and `ohi:stack-name` |
| `owner` | The circle that controls the resource |
| `name` | The resource's own short name, without the parts above |
| `attributes` | A list of extra parts at the end of the id |
| `tags` | Extra tags. A generated tag with the same key wins |
| `id_length_limit` | The longest id that is allowed: at least 6, or 0 for no limit |
| `delimiter` | What joins the parts, `-` by default |
| `enabled` | `false` gives an empty id and no tags |

Rarely needed: `stack_suffix` and `stack_name_enabled` (the `ohi:stack-name`
tag), `owner_propagation_enabled` (`false` keeps the owner from child labels),
`tag_prefix` and `tag_delimiter` (the `ohi:` in the tag keys),
`max_tag_key_length` and `max_tag_value_length`.

## Outputs

- `id`: the name for the resource. `id_full` is the same without the length limit.
- `tags`: all tags, `Name` included.
- `context`: for a child label, or for a module that takes this context.
- `name`, `namespace`, `region`, `stage`, `enabled`: the values it used.

## Mistakes to look for

Terraform reports none of the first five.

1. **An AWS region as `region`.** `region = "us-west-2"` is accepted, and ends up
   in every name: `vlt-us-west-2-dev-…`. Use `us`, and put the AWS region in
   `aws_region`.
2. **A `name` that repeats what the context has.** With `application = "mobile"`,
   `name = "mobile-api"` gives `…-mobile-mobile-api`.
3. **A `name` in a child of a label that already has one.** There is one place for
   a name, so the child's name **replaces** it. Below an `api` label,
   `name = "worker"` gives `…-mobile-worker`, the same as a separate `worker`
   next to it. To extend a name, use `attributes = ["worker"]`, which gives
   `…-mobile-api-worker`.
4. **A CloudPosse context as `context`.** Fields that this module doesn't know are
   dropped, so the region disappears from the id and the tags.
5. **A wrong stage inside `context`.** Only the `stage` input is checked, not a
   `stage` in a context that is written by hand.
6. **This context in a module that expects a CloudPosse one,** such as
   `luscii/ecs-service/aws`. `terraform validate` accepts it, and
   `terraform plan` fails with "Unsupported attribute".
7. **Turning a pipeline stage into a label stage without a mapping.** `test`,
   `acceptance` and `production` are refused. Map them as our services do:
   `{ test = "dev", acceptance = "stg", production = "prd" }[var.stage]`.
8. **Names or tags put together by hand** next to a label, such as
   `"${var.namespace}-${var.stage}-uploads"`. Add a child label.

## Patterns

**A resource with a short name limit,** such as a load balancer (32 characters):

```hcl
module "lb_label" {
  source  = "registry.connectstudios.com/omron/label/null"
  version = "~> 1.1"

  context         = module.label.context
  name            = "public-gateway"
  id_length_limit = 32
}
```

A longer id is cut off, and ends in a short hash that keeps it unique. The limit
is part of the context, so give a child label its own limit if it needs another.

**A name that is a path,** such as an SSM parameter:

```hcl
module "path" {
  source  = "registry.connectstudios.com/omron/label/null"
  version = "~> 1.1"

  context   = module.label.context
  delimiter = "/"
}
```

Its `id` is `vlt/us/dev/mobile`, so a parameter is `"/${module.path.id}/api-url"`.
Use only the `id`: its tags have slashes too, so take the tags from the normal
label.

**A resource without a stage, below a label that has one.** `stage = null` means
"take it from the context", and `stage = ""` is refused. Change the context:

```hcl
context = merge(module.label.context, { stage = null })
```

**Tags for everything in the configuration.** `default_tags` in the AWS provider can
be `module.label.tags`. Still give each resource the tags of its own label.
Otherwise its `Name` is the name of the whole configuration.

A resource can change a default tag, but can't leave it out. A resource without a
stage, as above, would get the `Stage` of the whole configuration again. The same
goes for an owner or a stack name that its label leaves out. If the configuration
has such a resource, only put tags in `default_tags` that every resource must have:

```hcl
default_tags {
  tags = {
    for key, value in module.label.tags : key => value
    if !contains(["Name", "Stage", "ohi:stack-name", "ohi:owner"], key)
  }
}
```
