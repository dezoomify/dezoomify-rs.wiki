Sometimes an image download seems to be starting successfully in dezoomify-rs, but it ends prematurely with an error that says "Could not get any tile for the image". Sometimes the error message is preceded by error messages mentioning "network error".

### What does it mean ?

This happens when dezoomify-rs has found the zoomable image protocol according to which the individual image tiles should be requested, it has made the requests, but they all failed.

### What to do ?

#### If the 

#### If you are using the *Generic Dezoomer*

If you are using the *generic* or the *custom YAML* dezoomer, and you see *404* errors, the problem is probably with your input to dezoomify-rs. 

You should check that the URL pattern you are giving to dezoomify-rs corresponds to actual image URLs that you can load in your web browser, and you can follow the [generic dezoomer tutorial]() or the [custom YAML dezoomer tutorial](https://github.com/lovasoa/dezoomify-rs/wiki/Usage-example-for-the-custom-YAML-dezoomer).