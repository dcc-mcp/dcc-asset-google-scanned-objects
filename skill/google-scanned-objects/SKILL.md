---
name: google-scanned-objects
description: Search and download Google Scanned Objects from Gazebo Fuel.
license: MIT
compatibility: "dcc-mcp-core 0.18+"
metadata:
  dcc-mcp:
    version: v0.1.0
    dcc: python
    layer: domain
    tags:
      - asset
      - google
      - scanned-objects
      - gazebo
      - cc-by
      - obj
      - download
    search-hint: "google scanned objects, gazebo fuel, household scans, cc-by 3d objects, obj model download"
    tools: tools.yaml
---

# Google Scanned Objects

Use this skill for GoogleResearch scanned object discovery and downloads from
Gazebo Fuel. Keep CC-BY attribution metadata with downloaded assets.

The download result attaches a fixed CC-BY notice without verifying each
model's terms; check the model license independently. The downloader does not
validate that the supplied model name or upstream file paths stay inside the
output directory. Use trusted names and paths; the file list is fetched again
during download, so an earlier listing is not a containment guarantee. Existing
files may be overwritten, and a failure can leave earlier files in place.
