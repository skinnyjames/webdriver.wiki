To start the driver with capabilities

```crystal
# see the api documentation for a full list of params.

caps = Webdriver::Capabilities::Chrome.new(insecure_certs: true, args: ["no-sandbox","headless", "disable-dev-shm-usage"]) 
browser = Webdriver::Browser.new :chrome, capabilities: caps

```

You can pass in [timeouts](https://skinnyjames.github.io/webdriver/Webdriver/Capabilities/Timeouts.html) and [proxy](https://skinnyjames.github.io/webdriver/Webdriver/Capabilities/Proxy.html) objects into the capabilities constructor 

browser specific options are called on the capabilities object. If you find options that aren't supported, make an issue and I will add them in.

