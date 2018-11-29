
## Installation
#### 1. Add 'ErxesSdk' to your podfile and run `pod install`
```ruby
target '<Your Target Name>' do
    pod 'ErxesSDK'
end
```
#### 2. In your AppDelegate config basic properties of ErxesSDK

- brandCode - generated unique code of your brand
- apiHost - erxes-widgets-api server url
- subsHost - erxes-api subscription url
- uploadUrl - erxes-api server url

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    Erxes.setBrandCode(code: "YDEdKj")
    Erxes.setHosts(apiHost: "http://localhost:3100/graphql",
            subsHost: "ws://localhost:3300/subscriptions",
            uploadUrl: "http://localhost:3300/upload-file")
    return true
}
```

#### 3. Start chat

Just call this function inside your own trigger function
```swift
@IBAction func btnClick(){
    Erxes.start()
}
```
If your application has already registered user provide info with this function

```swift
@IBAction func btnClick(){
    var data = [String : Any]()
    data["firstName"] = "Altantgerel"
    data["lastName"] = "Purev-Yondon"
    Erxes.start(email: "purevyondon.a@nmma.co", phone: "88998899", data: data)
}
```

