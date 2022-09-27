Below are the required steps to publish an update to the Apache Royale website.

The Apache Royale _production_ website is at the following URL:

https://royale.apache.org

The repository for the Apache Royale website is at the following URL:

https://github.com/apache/royale-website

The Royale production website is a _static site_, meaning that its content is _plain HTML and CSS_, and nothing is generated dynamically on the server for incoming requests. Instead, the website is built from Markdown files committed to the website's repository, and the generated HTML files are uploaded to Apache's servers. New commits to the repository are automatically detected by our CI server, which will build and deploy the site. We use an [_.asf.yaml_ file](https://s.apache.org/asfyaml) to configure Apache infrastructure.

The [Eleventy](https://www.11ty.dev) static site generator is used to convert the website content from Markdown (and supporting templates/layouts) to a static HTML site. The development and build process for Eleventy runs on [Node.js](https://nodejs.org/).

## Making changes to the website

Clone the [royale-website](https://github.com/apache/royale-website) repository:

```sh
git clone git@github.com:apache/royale-website.git
```

In the root of your local copy, install the required dependencies using npm.

```sh
cd royale-website
npm install
```

To start a local server for development, run the following command:

```sh
npm start
```

The output of this command will include the local URL you may use to view your changes. It is usually here:

http://localhost:8080

When you are happy with your changes to the Markdown files, commit them and push. The CI server should automatically build the site and deploy a new version within a few minutes.

```
git commit -m "A description of your changes"
```

## Notes

The following URLs must always be HTTP instead of HTTPS:

- http://apacheroyaleci2.westus2.cloudapp.azure.com:8080/job/royale-asjs/lastSuccessfulBuild/artifact/out/
- http://apacheroyaleci2.westus2.cloudapp.azure.com:8080/job/royale-asjs_jsonly/lastSuccessfulBuild/artifact/out/
- http://apache-royale-users.20374.n8.nabble.com/
- http://apache-royale-development.20373.n8.nabble.com/
- http://ns.adobe.com/mxml/2009