This are the needed steps to perform to publish an update in the Apache Royale website.

Apache Royale "production" website is in https://royale.apache.org, we have already a "pre-production" website in https://royale.codeoscopic.com/

Notice that production web is "plain html", and pre site is a "Wordpress site". So we use a plugin in Wordpress to generate the plain html final site, making it more performant and secure. Also having a Wordpress site is very convenient since it gives us a CMS, an interface to easy edit things, and solves look and feel through WP Themes. As well we can try/test things without compromise the production site.

People changing things in website must do it through pre-production website. This is the process:

1. Do as many changes you need through pre site. For that you must enter wp-admin (https://royale.codeoscopic.com/wp-admin). You must ask for user/pass in the list. Notice: Is important to know some WP fundamentals and know how we have organized the site to do changes right.

2. As you have all things correctly changed and published in presite, you need to generate the plain HTML site. So go to the left side bar WP menu and click in "Simply Static", then Click Blue big button "Generate Static Files"

3. Wait until the process finish, and click the link that will be know on screen: "Click here to download"

4. Once you have downloaded the zip, uncompress the file and overlay over your local repo copy of "royale-website". Notice you MUST be in branch así-site: https://github.com/apache/royale-website/tree/asf-site. NOTE: Ensure folders "/tourdejewel" and "/blog-examples" are not overlayed (you must ignore it since those come from other updates)

5. Before commit all the delta changes, you need to perform a find and replace operation in all repo to avoid problems in the final site.

6. Open your favorite text editor (for example I use BBEdit on Mac) that allows you to search in all files in the website and replace a string.

7. find `"disqusUrl":"\/\/`  and replace with `"disqusUrl":"https:\/\/` (This will fix Disqus in the production site)

8. Following links must be HTTP instead of HTTPS:

 * http://apacheroyaleci2.westus2.cloudapp.azure.com:8080/job/royale-asjs/lastSuccessfulBuild/artifact/out/
 * http://apacheroyaleci2.westus2.cloudapp.azure.com:8080/job/royale-asjs_jsonly/lastSuccessfulBuild/artifact/out/
 * http://apache-royale-users.20374.n8.nabble.com/
 * http://apache-royale-development.20373.n8.nabble.com/
 * http://ns.adobe.com/mxml/2009

Since we use a plugin to remove "http:" and "https:" and make the website safe for browsers, we need to search for this links (without http:/https: part) and add "http:" to them.

9. Finally you can commit all the changes to the branch but first __ensure to reset any changes in "/tourdejewel" and "/blog-examples" if any__ folders since those are not managed in Wordpress. Then as you commit in few seconds, the changes should be published automatically to production site

10. You can check the site in https://royale.apache.org, and ensure your changes are ok and you see, Disqus widget correctly showing in blog posts and the secure indicator in your browsers as in the following capture:

![dxxx](https://snag.gy/SWuZsc.jpg)

You should check as well one or more of the blog post to ensure Disqus comments are working as expected.

And that's all, you get you release of the Apache Royale website done! Enjoy! :)