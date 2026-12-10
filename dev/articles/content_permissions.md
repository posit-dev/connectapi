# Content Permissions

## Getting Started

To filter content by permissions, you first need a “baseline set of
content.” This could be all content on the server, all content in a
particular tag, etc.

> NOTE: performance will depend heavily on the size of this baseline set
> of content, because the permissions API today requires enumeration. To
> improve performance for large sets of content, you can use `pins` or
> caching on disk to reduce how often the requests must be re-executed.

We will start by deploying a few pieces of test content, two test users,
set access controls, and tags:

``` r

bnd <- bundle_static(system.file("logo.png", package = "connectapi"))
```

    ## Bundling directory (/tmp/Rtmpfg3ooY/bundledir211573b3dd1b)

``` r

content_1 <- deploy(client, bnd, title = "App 1")
```

    ## Getting content endpoint

    ## Found EXISTING content f7c89963-4c4d-4ce7-9795-e70fc0d11b99 with name mwlefoodfieexombwkkeulbfd on http://localhost:3939

    ## Uploading bundle

    ## Deploying bundle

``` r

content_2 <- deploy(client, bnd, title = "App 2")
```

    ## Getting content endpoint

    ## Found EXISTING content 4963f1c6-8e90-47f4-a69e-198b488644a7 with name pbcyvkgufivjubqtxvafbsnay on http://localhost:3939

    ## Uploading bundle

    ## Deploying bundle

``` r

user_restricted <- client$users_create("example_restricted", "restricted@example.com", password = create_random_name())
user_all <- client$users_create("example_all", "all@example.com", password = create_random_name())

invisible(create_tag_tree(client, "Example", "Permissions"))
```

    ## Posit Connect Tag Tree (filtered)
    ## └── Example
    ##    └── Permissions

``` r

tags <- get_tags(client)
tag_1 <- tags$Example$Permissions

set_content_tags(content_1, tag_1)
```

    ## Posit Connect Tag Tree (content)
    ## └── Example
    ##    └── Permissions

    ## Posit Connect Content Task: 
    ##   Content GUID: f7c89963-4c4d-4ce7-9795-e70fc0d11b99
    ##   URL: http://localhost:3939/connect/#/apps/f7c89963-4c4d-4ce7-9795-e70fc0d11b99
    ##   Task ID: ma7s3vyqS10t9cdq

``` r

set_content_tags(content_2, tag_1)
```

    ## Posit Connect Tag Tree (content)
    ## └── Example
    ##    └── Permissions

    ## Posit Connect Content Task: 
    ##   Content GUID: 4963f1c6-8e90-47f4-a69e-198b488644a7
    ##   URL: http://localhost:3939/connect/#/apps/4963f1c6-8e90-47f4-a69e-198b488644a7
    ##   Task ID: a40f3D9OiZ27XguP

``` r

content_add_user(content_1, user_restricted$guid, role = "viewer")
```

    ## Adding permission for user '22cad65e-5417-4e75-9c19-4625cbd22ef3' with role 'viewer'

    ## Posit Connect Content Task: 
    ##   Content GUID: f7c89963-4c4d-4ce7-9795-e70fc0d11b99
    ##   URL: http://localhost:3939/connect/#/apps/f7c89963-4c4d-4ce7-9795-e70fc0d11b99
    ##   Task ID: ma7s3vyqS10t9cdq

``` r

content_add_user(content_1, user_all$guid, "viewer")
```

    ## Adding permission for user '06ed4aba-747a-42d3-876e-3a74352f203a' with role 'viewer'

    ## Posit Connect Content Task: 
    ##   Content GUID: f7c89963-4c4d-4ce7-9795-e70fc0d11b99
    ##   URL: http://localhost:3939/connect/#/apps/f7c89963-4c4d-4ce7-9795-e70fc0d11b99
    ##   Task ID: ma7s3vyqS10t9cdq

``` r

content_add_user(content_2, user_all$guid, "viewer")
```

    ## Adding permission for user '06ed4aba-747a-42d3-876e-3a74352f203a' with role 'viewer'

    ## Posit Connect Content Task: 
    ##   Content GUID: 4963f1c6-8e90-47f4-a69e-198b488644a7
    ##   URL: http://localhost:3939/connect/#/apps/4963f1c6-8e90-47f4-a69e-198b488644a7
    ##   Task ID: a40f3D9OiZ27XguP

## Retrieve the Content List

The
[`content_list_with_permissions()`](https://posit-dev.github.io/connectapi/dev/reference/content_list_with_permissions.md)
function is the core of what we want. However, it defaults to return
*all content on the server.* For some servers, this is very expensive
(and can take 30 minutes or more).

Instead, we recommend using the `.p` argument to define a “predicate”
function (in the style of
[`purrr::keep()`](https://purrr.tidyverse.org/reference/keep.html)) that
determines which records to keep. Since all this predicate has access to
is the “content list” itself, we will retrieve a list of Content GUIDs
first.

``` r

my_tag_content <- content_list_by_tag(client, tag_1)
content_guids <- my_tag_content$guid

c_with_p <- content_list_with_permissions(client, .p = ~ .x$guid %in% content_guids)
```

    ## Getting content list

    ## Getting permission list

``` r

# another approach, with a function
c_with_p <- content_list_with_permissions(client, .p = function(.x) {
  .x$guid %in% content_guids
})
```

    ## Getting content list
    ## Getting permission list

``` r

# notice the "permission" column:
c_with_p$permission
```

    ## [[1]]
    ## # A tibble: 2 × 5
    ##   id    content_guid                         principal_guid principal_type role 
    ##   <chr> <chr>                                <chr>          <chr>          <chr>
    ## 1 3     4963f1c6-8e90-47f4-a69e-198b488644a7 06ed4aba-747a… user           view…
    ## 2 NA    4963f1c6-8e90-47f4-a69e-198b488644a7 a91b8aa6-f924… user           owner
    ## 
    ## [[2]]
    ## # A tibble: 3 × 5
    ##   id    content_guid                         principal_guid principal_type role 
    ##   <chr> <chr>                                <chr>          <chr>          <chr>
    ## 1 1     f7c89963-4c4d-4ce7-9795-e70fc0d11b99 22cad65e-5417… user           view…
    ## 2 2     f7c89963-4c4d-4ce7-9795-e70fc0d11b99 06ed4aba-747a… user           view…
    ## 3 NA    f7c89963-4c4d-4ce7-9795-e70fc0d11b99 a91b8aa6-f924… user           owner

## Filter the Content List

We added a helper function to the package that should filter the content
list for you:
[`content_list_guid_has_access()`](https://posit-dev.github.io/connectapi/dev/reference/content_list_with_permissions.md)

In a Shiny application or other personalized context (i.e. using
`session$user`), you then filter the content list to only what a user
should see (using the `permissions` column returned above)

``` r

# restricted has access
content_list_guid_has_access(c_with_p, user_restricted$guid) %>% .$title
```

    ## [1] "mwlefoodfieexombwkkeulbfd"

``` r

# "all" has access
content_list_guid_has_access(c_with_p, user_all$guid) %>% .$title
```

    ## [1] "pbcyvkgufivjubqtxvafbsnay" "mwlefoodfieexombwkkeulbfd"

## Display the Content List

We plan to build a full example in Shiny (and to show example code
below). However, suffice it to say that for RStudio Connect version
1.9.0 or newer,
[`connectwidgets`](https://pkgs.rstudio.com/connectwidgets/) is a great
way to plan to display your data, and provides several helpers for doing
so!
