## Getting Started - tvOS

The first step is to fetch the latest version of the TruexAdRenderer. The easiest way to add the TruexAdRenderer is via Cocoapod. The renderer will be maintained and distributed on Github.


### Adding the Renderer

In your app's `Podfile`:

1. Add a new source entry with the url: <https://github.com/socialvibe/cocoapod-specs.git>
2. Also, you will need to add these 2 sources
```
source 'https://github.com/Innovid/cocoapods-spec.git'
source 'https://github.com/YOU-i-Labs/YouiTVAdRenderer-CocoaPod.git'
```
3. Under your pod dependencies, add `pod 'TruexAdRenderer', '~> 3.7'`


#### Example app's Podfile

```
platform :tvos, '10.0'

source 'https://github.com/CocoaPods/Specs.git'
source 'https://github.com/socialvibe/cocoapod-specs.git'
source 'https://github.com/Innovid/cocoapods-spec.git'
source 'https://github.com/YOU-i-Labs/YouiTVAdRenderer-CocoaPod.git'

target 'TruexGoogleReferenceApp' do
    use_frameworks!
    pod 'TruexAdRenderer', '~> 3.7'
    pod 'IMA', :path => './IMA'
end
```

* * *

## Next Steps


### Integration Example - Google Ad Manager (GAM) DAI SDK Integration Example

Here is a [reference application][gam] that outlines how to use the Google Ad Manager (GAM) DAI SDK with the TruexAdRenderer.

### Integration Documentation

The [TruexAdRenderer documentation][docs] outlines how to use the TruexAdRenderer. Included within the documentation is a description of the public API for the TruexAdRenderer as well as a description of the event flow.

[gam]: https://github.com/socialvibe/truex-tvos-google-ad-manager-reference-app
[docs]: https://github.com/socialvibe/truex-tvos-integrations/blob/develop/DOCS.md




