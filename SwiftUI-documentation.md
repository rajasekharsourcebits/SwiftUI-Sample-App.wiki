# SwiftUI
SwiftUI is a completely new framework that allows you to design and develop user interfaces declaratively and with less code. Unlike UIKit, which is commonly used in conjunction with storyboards, SwiftUI is completely software-based. However, SwiftUI syntax is very easy to understand, and a SwiftUI project can be quickly viewed using Automatic Preview.
SwiftUI was created for cross-platform use to build applications with less code than UIKit but with the same complexity.

## Drawbacks of SwiftUI

### Let’s start with the drawbacks of SwiftUI:

* It supports only iOS 13 and Xcode 11. By switching to them, you abandon users of older versions of iOS, which is a radical move devoid of concern for the user. But since Apple annually updates its list of supported iOS versions, I think SwiftUI will be used more over the next two years as users install the latest iOS version.
* It’s still very young, so there isn’t much data on Stack Overflow. This means that you can’t get much help resolving complicated issues.
* It doesn’t allow you to examine the view hierarchy in Xcode Previews.

## Benefits of SwiftUI

### Now let’s talk about the pros of SwiftUI, which exceed the cons in number:

* It’s easy to learn, and the code is simple and clean. It can be mixed with UIKit using UIHostingController.
* It allows you to easily manage themes. Developers can easily add dark mode to their apps and set it as the default theme, and users can easily enable dark mode. Besides, it looks awesome.
* SwiftUI provides mechanisms for reactive programming enthusiasts with BindableObject, ObjectBinding, and the whole Combine framework.
* It offers Live Preview. This is a very convenient and progressive way to see the results of code execution in real-time without having to build. I’m not sure if it somehow affects the processor. So far, I’ve noticed a delay provoked by the use of Live Preview, but I think Apple will soon make improvements.
* SwiftUI no longer needs Interface Builder. It was replaced by Canvas, an interactive interface editor. When writing code, the visual part in Canvas is automatically generated, and when you create visual presentation elements, they automatically appear in the code.
* Your application will no longer crash if you forget to update the @IBOutlet association with the variable.
There’s no AutoLayout or related problems. Instead, you use things like HStack, VStack, ZStack, Groups, Lists, and more, unlike AutoLayout, SwiftUI always produces a valid layout. There’s no such thing as an ambiguous or unsatisfiable layout. SwiftUI replaces storyboards with code, making it easy to create a reusable view and avoid conflicts related to the simultaneous use of one project by the development team.
