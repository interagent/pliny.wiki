[Cross-origin resource sharing](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) allows you to expose APIs to web applications running in other domains.

By default web apps only have access to resources running in their own domain. For obvious reasons: we don't want a web page in `evil.com` to make AJAX requests to `https://mail.google.com/mail` carrying the cookies you have for your Gmail account.

But this is a problem only for apps relying on cookies for authentication. Since Pliny doesn't, it exposes all its endpoints to web pages in any domain via CORS, so they can consume your API just like any other client – as long as they provide the same credentials you require elsewhere, of course.

Further reading:

- [CORS middleware in Pliny](https://github.com/interagent/pliny/blob/master/lib/pliny/middleware/cors.rb)
- [Wikipedia](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)