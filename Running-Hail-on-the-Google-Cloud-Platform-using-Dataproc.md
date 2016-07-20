1.  You will need a Google Cloud Platform (GCP) account.  If you don't have one, go to [Google Cloud](https://cloud.google.com/) and sign up.

2. Install the Google Cloud Software Development Kit (SDK): [Google Cloud SDK](https://cloud.google.com/sdk/).  The SDK includes convenient command line tools for accessing Google Cloud products.  When you set up the command line tools, make the default region us-central1 and the default zone us-central1-f.

3.  Go to your [Cloud Console](https://console.cloud.google.com/).  From the console, you can create Google Storage buckets, upload files, and create Dataproc clusters.  To go to individual Google Cloud product pages, click on the three lines next to "Google Cloud Platform" in the upper right corner.

    You can do most actions either from the console or the command line tools.  Most console pages have a link to give you the equivalent command line.

4. You can use `gsutil` to copy data to/from Google Storage.  Note!  There are (significant!) egress charges for downloading large amounts of data from Google.  Please be careful.  For example, `gsutil cp /path/to/local/file gs://bucket/path/to/cloud/file`.

1. Install Hail.  Build the shadowJar and place it in a bucket.  For broad-ctsa users, it is already installed in `gs://hail-common/hail-all-spark-004ae13.jar`.

1. Create a Dataproc cluster.

1. Submit a Hail job against the cluster, for example:

    ```
$ gcloud dataproc jobs submit spark --cluster <clustername> --jar gs://hail-common/hail-all-spark-004ae13.jar --class org.broadinstitute.hail.driver.Main args...
```

1. Shut down your Dataproc cluster!
