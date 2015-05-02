A rewrite of the [HitProxy](https://github.com/hultqvist/hitproxy/) HTTP proxy inspired by the Firefox addons
[RequestPolicy](https://www.requestpolicy.com/) and
[RefControl](http://www.stardrifter.org/refcontrol/).

Compared to HitProxy this one will work with SSL encrypted requests and has a better user interface in the browser.

## How it works

With every website and image the browser sends a request.
This extension looks at every request, where it comes from(Referer header) and where it is going(URL). It only looks at the domain-name part(example.com), not the path(example.com<del>/path/inside/website.html</del>)

Each pair of requests are presented to you on the extension popup or the "Tracked" options page.
From there you can set the <strong>action</strong> you want applied to every matching request.
Wildcards can be used in the beginning of the domain by using "*" or by checking the checkbox to the left of the textbox.

The actions defined in the matching filter or the default setting define what modifications are done to the request.
You define what each actions do in the options page:

 * Block - Prevent the request from being sent
 * User-Agent - Remove, simplify, or randomize the User-Agent header
 * Referer - Remove the header that tells from where that image was loaded.
 * Cookie - Block them
 * Accept header - There are a few of them, here you can specify what you want to accept.