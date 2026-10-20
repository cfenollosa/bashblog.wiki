Since 2.11 (commit ba3365a) bashblog supports "static" pages. 

They are inspired by wordpress "Pages" (as opposed to "Posts") and they are meant to be used as a middle ground between regular posts and "external" html pages -- see end of this article.

The way they are implemented is as follows:

* Create them as a normal blog post
* Add a special tag to the post. By default this tag is `staticpage`, [see code](https://github.com/cfenollosa/bashblog/blob/ba3365a9734a380ba2c1e901dd1f7253953449f4/bb.sh#L96)
* The post will live along the rest, and will be managed by bashblog, but it will behave differently than regular posts:
  * It will not display the title and author at the top of the post (`<h3>` hidden)
  * It will not display the tags at the end of the post (`<p>` hidden)
  * It will not appear on the homepage, the RSS feed, the tag_index or the archive_index

---

If you want to be able to place any arbitrary .html files inside the bashblog folder but DO NOT use bashblog to manage them, that is a different feature. Please read [[How to add .html files which are ignored by bashblog]]