
## Installation
#### 1. Add 'ErxesSdk' to your podfile and run `pod install`
```ruby
target '<Your Target Name>' do
    pod 'ErxesSDK'
end
```
#### 2. In your AppDelegate config basic properties of ErxesSDK
Opensource version:
- brandCode - generated unique code of your brand
- erxesWidgetsApiUrl - erxes-widgets-api url
- erxesApiUrl - erxes-api url


```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    Erxes.setup(erxesWidgetsApiUrl: "http://localhost:3100",
                    erxesApiUrl: "http://localhost:3300",
                    brandCode: "brandCode")
    return true
}
```

Saas version:
- brandCode - generated unique code of your brand
- companyName - Your registered company name



```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    Erxes.setupSaas(companyName: "companyName", brandCode: "brandCode")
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
    var messengerData = [String:Any]()
    messengerData["user data key"] = "value"
    Erxes.start(data: messengerData)
}
```

