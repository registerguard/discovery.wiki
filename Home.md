##The 'S3Response Error: 301 Moved Permanently' thing ... ##

If you get this:
```bash
$ tarbell publish production

Deploying Discovery 2016 to production (cloud.registerguard.com/discovery)

Using default bucket credentials

Error: S3 error! See below:

S3ResponseError: 301 Moved Permanently

```

Open `~/.boto` and change your host to the region that your production bucket is in. i.e., `host = s3-us-west-1.amazonaws.com`. The save and re-run the above. It otta work!

***

## [Mapping a Google Doc Spreadsheet](https://www.mapbox.com/blog/mapping-google-doc-spreadsheet/)  
## [MapBox GitHub page for Geo for GoogleDocs](https://github.com/mapbox/geo-googledocs/)
