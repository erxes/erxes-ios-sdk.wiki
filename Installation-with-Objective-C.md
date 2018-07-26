## Installation

#### 1. Add 'ErxesSdk' to your podfile and run `pod install`
```ruby
use_modular_headers!

target '<Your Target Name>' do
    pod 'ErxesSDK'
end
```
<blockquote>
Don't forget to put use_modular_headers! at top of the Podfile in objective-c projects
</blockquote>

#### 2. Config basic properties of ErxesSDK in your AppDelegate 

- brandCode - generated unique code of your brand
- apiHost - erxes-widgets-api server url
- subsHost - erxes-api subscription url
- uploadUrl - erxes-api server url

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    [Erxes setBrandCodeWithBrandCode:@"YOUR_BRAND_CODE"];
    [Erxes setHostsWithApiHost:@"ERXES_API_HOST" subsHost:@"ERXES_SUBSCRIPTION_HOST"];
    return YES;
}
```

#### 3. Start chat

Just call this function inside your own trigger function

```objc
- (IBAction)btnClick:(id)sender {
    [Erxes start];
}
```

If your application has already registered user provide info with this function

```objc
- (IBAction)btnClick:(id)sender {
    [Erxes startWithUserEmailWithEmail:@"test@test.com"];
}
```