# How to Release

It all starts with Jenkins, which continuously builds, tests and integrates our repos.

The important job now is called "releasability_pipeline" and you can find it [here](https://ci.tightdb.com/job/releasability_pipeline/).

On the left side of the page you can see the latest builds. Every one marked with a blue ball is releasable. Just click on the desired one. For this document let's use [build number 101](https://ci.tightdb.com/job/releasability_pipeline/101/).

Now click on the "Build Graph" button on the left: [direct link](https://ci.tightdb.com/job/releasability_pipeline/101/BuildGraph/). Here you can see the single jobs of the pipeline and the dependency graph.

Now you can click on the job title of the relevant jobs to access the artifacts.

| Job Name      | Artifacts                                   |
| ------------- | ------------------------------------------- |
| objc_ios      | realm-framework-ios.zip                     |
| objc_examples | realm-obj-examples.zip                      |
| objc_docs     | realm-docs.tgz, realm-docset.tgz, realm.xar |

All those files, apart from `realm-docs.tgz` must be places in the static.realm.io S3 bucket.

**TODO:** Fill in precise path in the bucket for those files to be uploaded to, possibly as another column in the table above

The `realm-docs.tgz`must be decompressed and placed in the proper folder of the realm.io repo.
