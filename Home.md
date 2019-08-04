Welcome to the smalien wiki!

# About
Investigating how an application handles users’ privacy sensitive information is essential for mobile security researchers to understand behavior of the application and determine whether it is harmless or malicious. Our information flow analysis and information leakage detection tool, called SMALIEN, should be a good buddy when you start a journey of Android application analysis. Once you give an application to our tool, it understands the application thoroughly by executing static information flow analysis of Dalvik bytecode files extracted from the application. It performs not only static analysis but also dynamic analysis, implicit information flow detection, and privacy policy enforcement (PPE) at runtime by parasitizing the application. Smalien instruments additional bytecode to the application, and the bytecode executes dynamic analysis when the application has launched on an Android device.

# Setup
- [Key preparation](https://github.com/h1nayoshi/smalien/wiki/Preparing-a-private-key-for-signing-apks)

# [Usage](https://github.com/h1nayoshi/smalien/wiki/Usage)

# Demonstration
- [Real-world application analysis](https://github.com/h1nayoshi/smalien/wiki/Real-world-application-analysis)
- [Privacy policy enforcement against implicit information flows](https://github.com/h1nayoshi/smalien/wiki/Privacy-policy-enforcement-against-implicit-information-flows)