<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# Face Recognition SDK for iOS with Liveness Detection

This repository demonstrates real-time face recognition and face liveness detection on iOS using the KBY-AI Standard Face SDK. It is suitable for eKYC, biometric authentication, and time and attendance apps.

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/u/kbyai)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

### Face SDK (Mobile) Features

  | Basic      | Standard (this repository) | Premium |
  |------------------|------------------|------------------|
  | Face Detection        | <b>Face Detection</b>    | Face Detection |
  | Face Liveness Detection        | <b>Face Liveness Detection</b>    | Face Liveness Detection |
  | Pose Estimation        | <b>Pose Estimation</b>    | Pose Estimation |
  |         | <b>Face Recognition</b>    | Face Recognition |
  |         |         | 68-Point Face Landmark Detection |
  |         |         | Face Quality Calculation |
  |         |         | Face Occlusion Detection |
  |         |         | Eye Closure Detection |
  |         |         | Age and Gender Estimation |

### Face SDK (Mobile) Repositories

  | No.      | Repository | SDK Details |
  |------------------|------------------|------------------|
  | 1        | [Face Liveness Detection - Android](https://github.com/kby-ai/FaceLivenessDetection-Android)    | Basic SDK |
  | 2        | [Face Liveness Detection - iOS](https://github.com/kby-ai/FaceLivenessDetection-iOS)    | Basic SDK |
  | 3        | [Face Recognition + Face Liveness Detection - Android](https://github.com/kby-ai/FaceRecognition-Android)    | Standard SDK |
  | ➡️        | <b>[Face Recognition + Face Liveness Detection - iOS](https://github.com/kby-ai/FaceRecognition-iOS)</b>    | <b>Standard SDK</b> |
  | 5        | [Face Recognition + Face Liveness Detection - Flutter](https://github.com/kby-ai/FaceRecognition-Flutter)        | Standard SDK |
  | 6        | [Face Recognition + Face Liveness Detection - Ionic Cordova](https://github.com/kby-ai/FaceRecognition-Ionic-Cordova)        | Standard SDK |
  | 7        | [Face Recognition + Face Liveness Detection - React Native](https://github.com/kby-ai/FaceRecognition-React-Native)        | Standard SDK |
  | 8        | [Face Attribute - Android](https://github.com/kby-ai/FaceAttribute-Android)        | Premium SDK |
  | 9        | [Face Attribute - iOS](https://github.com/kby-ai/FaceAttribute-iOS)        | Premium SDK |
  | 10        | [Face Attribute - Flutter](https://github.com/kby-ai/FaceAttribute-Flutter)        | Premium SDK |

> Looking for the server version? See the [KBY-AI product catalog](https://github.com/kby-ai/Product).

## Download on the App Store

<a href="https://apps.apple.com/us/app/kby-ai-face-recognition/id6448648922" target="_blank">
  <img alt="Download on the App Store" src="https://user-images.githubusercontent.com/125717930/235276083-d20fe057-214d-497c-a431-4569bbeed2fe.png" height=80/>
</a>

## Performance Video

Watch the [demo video on YouTube](https://www.youtube.com/watch?v=HpDggnWsG1c) to see it in action.

[![iOS face recognition demo video](https://img.youtube.com/vi/HpDggnWsG1c/0.jpg)](https://www.youtube.com/watch?v=HpDggnWsG1c)

## Screenshots

<p float="left">
  <img alt="iOS face recognition screenshot 1" src="https://github.com/kby-ai/FaceRecognition-iOS/assets/125717930/ef13ae4c-0347-4001-aa05-4150cfbf94e2" width=300/>
  <img alt="iOS face recognition screenshot 2" src="https://github.com/kby-ai/FaceRecognition-iOS/assets/125717930/12f7d09e-65a1-441b-a01f-e1eda8c1fab2" width=300/>
</p>

<p float="left">
  <img alt="iOS face recognition screenshot 3" src="https://user-images.githubusercontent.com/125717930/232952720-dbe1b61e-e993-4caa-bb52-074f1779df39.png" width=300/>
  <img alt="iOS face recognition screenshot 4" src="https://user-images.githubusercontent.com/125717930/232952741-ecbbf7fe-5c0f-41ff-b7df-7f119e016d0a.png" width=300/>
</p>

<p float="left">
  <img alt="iOS face recognition screenshot 5" src="https://user-images.githubusercontent.com/125717930/232952852-12e195a0-d2df-473c-8cc2-e5292adca14d.png" width=300/>
  <img alt="iOS face recognition screenshot 6" src="https://github.com/kby-ai/FaceRecognition-iOS/assets/125717930/ec295406-07a7-49e6-b8e8-b5b94e47946b" width=300/>
</p>

## SDK License

This SDK requires a license for each bundle ID.

This code shows how to activate the SDK with your license key:

https://github.com/kby-ai/FaceRecognition-iOS/blob/53cec3872bf52f772e7025be65db54fe4880484d/FaceRecognition/ViewController.swift#L36-L45

To request a license, contact the KBY-AI team:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## About SDK

### Setup

1. Copy the SDK (`facesdk.framework` folder) to the root folder of your project.

2. Add the SDK framework to your project in Xcode.

> Project Navigator > General > Frameworks, Libraries, and Embedded Content

![iOS face recognition example](https://user-images.githubusercontent.com/125717930/231925359-ef30b3c0-d2d9-4b32-ae57-80b42b021b91.png)

3. Add the bridging header to your project settings.

> Project Navigator > Build Settings > Swift Compiler - General

![iOS face recognition example](https://user-images.githubusercontent.com/125717930/232944333-9bd57f0c-1a11-4e2e-9a8f-e387323f0919.png)

### Initializing the SDK

**Step 1**

Activate the SDK with the license key you received.
```swift
FaceSDK.setActivation("...") 
```

Returns `SDK_SUCCESS` if activation succeeds, or an error code otherwise.

**Step 2**

After activation, initialize the SDK.
```swift
FaceSDK.initSDK()
```
Returns `SDK_SUCCESS` if initialization succeeds, or an error code otherwise.

### Face Detection and Liveness Detection

A single function performs both face detection and face liveness detection:
```swift
let faceBoxes = FaceSDK.faceDetection(image)
```

https://github.com/kby-ai/FaceRecognition-iOS/blob/53cec3872bf52f772e7025be65db54fe4880484d/FaceRecognition/CameraViewController.swift#L111-L117

The function takes a `UIImage` and returns a list of `FaceBox` objects, each containing the face rectangle, liveness score, and face angles (`yaw`, `roll`, and `pitch`).

### Create Templates

This function creates a face template from a `UIImage`. Use the template to verify a person's identity.

```swift
let templates = FaceSDK.templateExtraction(capturedImage, faceBox: faceBox)
```

https://github.com/kby-ai/FaceRecognition-iOS/blob/53cec3872bf52f772e7025be65db54fe4880484d/FaceRecognition/CameraViewController.swift#L125-L129

It takes a `UIImage` and a `FaceBox`.

It returns the template as a `Data` object.

### Calculate Similarity

The `similarityCalculation` function compares two face templates.

```swift
let similarity = FaceSDK.similarityCalculation(templates, templates2: personTemplates)
```

It returns a similarity score that indicates how likely it is that both templates belong to the same person.
