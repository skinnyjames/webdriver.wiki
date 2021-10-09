Welcome to the webdriver wiki!

*  [Capabilities](https://github.com/skinnyjames/webdriver/wiki/Capabilities)
*  [Locating elements](https://github.com/skinnyjames/webdriver/wiki/Locating-elements)
*  [Form handling](https://github.com/skinnyjames/webdriver/wiki/Forms)


### navigation

```crystal
browser = Webdriver::Browser.new :chrome
browser.goto "http://www.google.com"
browser.goto "http://www.yahoo.com"
browser.back
browser.forward
browser.refresh
File.open("test.png", "w") do |f|
  f << Base64.decode_string(browser.screenshot)
end
```

### scripts

```crystal
browser.execute_script("alert('hello world')")
browser.alert # hello world
browser.dismiss_alert
```