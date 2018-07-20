## Installation

```ruby
pod 'ErxesSDK', :git => 'https://github.com/erxes/erxes-ios-sdk.git'
```
put this line at top of the Podfile

```ruby
use_modular_headers!
```

```objc
@import ErxesSDK;
```

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    [Erxes setBrandCodeWithBrandCode:@"YOUR_BRAND_CODE"];
    [Erxes setHostsWithApiHost:@"ERXES_API_HOST" subsHost:@"ERXES_SUBSCRIPTION_HOST"];
    return YES;
}
```

```objc
- (IBAction)btnClick:(id)sender {
    [Erxes startWithUserEmailWithEmail:@"test@test.com"];
}
```
or
```objc
- (IBAction)btnClick:(id)sender {
    [Erxes start];
}
```