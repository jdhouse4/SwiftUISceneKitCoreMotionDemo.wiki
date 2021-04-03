# SwiftUISceneKitCoreMotionDemo

Welcome to the SwiftUISceneKitCoreMotionDemo wiki!

## Why?

When Apple announced at WWDC20 during the State of the Union presentation that SCNSceneView had been brought over to SwiftUI as SceneView, I literally shouted out with joy. No more UIViewRepresentable bandaid needed to get SceneKit to work in SwiftUI.

Unfortunately, Apple's [SceneView documentation](https://developer.apple.com/documentation/scenekit/sceneview) is very sparse. There is a basic description of the arguments a SceneView takes and that's about it. There is no discussion of how to use SceneView with SCNSceneRendererDelegate to do more than have a simple SceneKit SwiftUI app. Nor was there an update to Apple's venerable SceneKit sample app. Lastly, Apple didn't update the SceneKit template within Xcode 12. Looking at the posts on Apple's developer forums by those seeking some insight into using SceneView makes clear that the dearth of supporting documentation made working with the new SceneView a bit of a challenge even for those of us who had worked on-and-off with SceneKit, never mind what it meant to those just coming in to look at working with SceneKit in SwiftUI.


