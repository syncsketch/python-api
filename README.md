# SyncSketch Python API

This package provides methods to communicate with the syncsketch servers and wraps CRUD (create, read, update, delete) methods to interact with Reviews.

[![PyPI](https://img.shields.io/pypi/v/syncsketch?color=blue)](https://pypi.org/project/syncsketch/)
![PyPI - Python Version](https://img.shields.io/pypi/pyversions/syncsketch)
![PyPI - License](https://img.shields.io/pypi/l/syncsketch)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

Sign up for an account at
[SyncSketch.com](https://syncsketch.com)

API access requires an enterprise level account.

# Documentation

[Read the full documentation here](https://syncsketch.github.io/python-api/)

You can also find example code snippets below

# Overview

SyncSketch is a synchronized visual review tool for the Film/TV/Games industry.

### Getting Started

#### Compatibility
This library was tested with and confirmed on python versions:
- 2.7.14+ (see note below)
- 3.7 (see note below)
- 3.8
- 3.9
- 3.10
- 3.11
- 3.12
- 3.13
- 3.14

> **Python 2.7 & 3.7 Deprecation Notice:** Python 2.7 and 3.7 have reached end-of-life and are no longer actively supported by the Python community. While existing functionality in this library will continue to work on these versions, new features and improvements will only be tested against Python 3.8 and above. We recommend upgrading to a supported Python version.

#### Installation

[PyPi package](https://pypi.org/project/syncsketch/)

Install using `pip`...

```bash
pip install syncsketch
```

### Data hierarchy

Within SyncSketch there is a basic data hierarchy that makes it easy to manage your resources

- Account (aka Workspace)
- Project
- Review
- ReviewItem (many-to-many connection table)
- Item
- Frame (aka comment or sketch)

Users can be connected to a workspace and/or project, and may have different permissions on each connection.
It's important to know which connections and permissions your api user has to ensure you can build your integration.
You can find these permissions in the website or ask an admin from your project/workspace.

What does this mean?

_These depend on the specific permission level_

- Account/Workspace connection means you can
  - Edit settings on the workspace
  - Invite new workspace level users
  - Manage projects in the account
  - Workspace level users also get all the permissions listed below in projects
- Project connection means you can
  - Edit settings on the project
  - Invite new project level users
  - Manage reviews in the project
  - Manage items in the reviews
  - Manage comments or sketches on items

### Basic Examples

This page includes simple examples to get you started working with our api, but does not show all the methods or parameters that you can use.
We recommend you read the [source code](https://github.com/syncsketch/python-api/blob/master/syncsketch/syncsketch.py) to see all options. 

#### Authentication
Before we can start working, we need to get an `API_KEY` which you can obtain from the syncsketch [settings page](https://syncsketch.com/pro/#/userProfile/settings). Follow the given link, login and scroll down to the bottom headline `Developer Options` to see your 40 character API-Key.


Setting up a connection with your SyncSketch projects is as easy as following. 

```python
from syncsketch import SyncSketchAPI

username = "username"
api_key = "api-key-123"

s = SyncSketchAPI(username, api_key)

# Verify your credentials work
s.is_connected()

# Display your current user data
s.get_current_user()
```

If you got a `200` response, you successfully connected to the syncsketch server! You can proceed with the next examples. We will skip the setup code for the next examples and the snippets will rely on each other, so make sure you run them one by one.


##### 1) Choose your account

Before we can create/read/update/delete projects and/or reviews, we need to select an Account (internal api name for Workspace)

```python
# Get a list of workspaces your user has access to
accounts = s.get_accounts()
first_account = accounts["objects"][0]
```

IMPORTANT: You may not see anything in the array returned from `s.get_accounts()`.
This means your user is connected directly to the project(s) and not an account.
If so you can skip this and proceed to fetching `s.get_projects()`.

##### 2) Interact with Projects

Projects are nested under an Account/Workspace

```python
# List projects your user has access to
s.get_projects()
```

Let's create a project with the selected account

```python
project = s.create_project(first_account["id"], 'DEV Example Project', 'DEV API Testing')
```

This creates a new Project called `Dev Example Project` with the description `DEV API Testing`

##### 3) Create a review

We can now add a Review to our newly created Project using it's `id`

```python
review = s.create_review(project['id'], 'DEV Review (api)','DEV Syncsketch API Testing')
```

##### 4) Get list of reviews

```python
print(s.get_reviews_by_project_id(project['id'])
```

##### 5) Upload a review item

You can upload a file to the created review with the review id, we provided one example file in this repo under `examples/test.webm` for testing.

```python
item_data = s.upload_file(review['id'], 'examples/test.webm')
```

If all steps were successful, you should see the new item under the review in the web-app. 

### Additional Examples

##### Get a review from a review url link

If you have a review link and want to get the review data, first you need to get the uuid from the link

```python
review_link = "https://syncsketch.com/sketch/abcdefg1234/"

review_uuid = review_link.split('/')[4]

# Then you can get the review data
review_data = s.get_review_by_uuid(review_uuid)
```

##### Adding a user to the project
```python
  added_users = s.add_users_to_project(
      project_id,
      [
          {'email': 'test@syncsketch.com', 'permission':'viewer'}
      ],
      "This is a note to include with the welcome email"
  )
  print(added_users)
```


##### Update sort order of items in a review
```python
response = s.sort_review_items(
    review_id,
    [
        { "id": 111, "sortorder": 0 },
        { "id": 222, "sortorder": 1 },
        { "id": 333, "sortorder": 2 },
    ]
)
print(response)
# {u'updated_items': 3}
```


##### Add existing media to another review

To keep an item in its original review, open **Project Overview**, select the item
in the review's media drawer, and choose **Add to…**. Select the destination
review in the same workspace and click **Add Items**. This reuses the media
without uploading it again. Comments and sketches stay in the original review.
See [Copying Items Into Other Reviews](https://support.syncsketch.com/hc/en-us/articles/32393912996500-Copying-Items-Into-Other-Reviews).

The Python client does not currently expose **Add to…**. `update_review` edits
review details such as the name and description. Passing item data to it does
not add the item. The deprecated `connect_item_to_review` makes no request.

##### Move items from one review to another

Use `move_items` when the item should leave the original review and take its
comments and sketches with it.

```python
response = s.move_items(
    new_review_id,
    [
        {
            "review_id": old_review_id,
            "item_id": item_id,
        }
    ]
)
```


##### Traverse all projects
```python
projects = s.get_projects()

for project in projects['objects']:
    print(project)
```

### Publishing a New Release

1. Update the version in both `setup.py` and `syncsketch/__init__.py` (keep them in sync).

2. Build the distribution:
```bash
python -m build
```

3. Verify the build artifacts in `dist/`:
```bash
ls dist/syncsketch-<version>*
```

4. Upload to PyPI:
```bash
python -m twine upload dist/syncsketch-<version>*
```

To test with TestPyPI first:
```bash
python -m twine upload --repository testpypi dist/syncsketch-<version>*
```

Requires the `build` and `twine` packages (`pip install build twine`).
