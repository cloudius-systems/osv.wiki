Porting of Clojure application to OSv is very similar to [[Porting Java applications to OSv]].
Assuming you already have an image with a JDK, you need to

1. Create a Jar including Clojure, your application and any other dependency. The easiest way to do the is using ```lein uberjar```

2. Upload the Jar and any other require files to OSv. This can be does on:
  * runtime, using [SCP](http://en.wikipedia.org/wiki/Secure_copy) or the [file API](http://osv.io/api/swagger-ui/dist/index.html#!/file.json/upload_post_2)
  * in advance, creating an OSv image using [Capstan](http://osv.io/capstan/)

Second method is both easier and more efficient, making the application ready-to-go as the VM boot.

Examples of Clojure application on OSv:
* [Hello World](https://github.com/tzach/capstan-example-clojure)
* [Riemann](https://github.com/tzach/riemann), more on the Riemann port [here](http://osv.io/blog/blog/2014/04/22/riemann-on-osv/)
