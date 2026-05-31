AI-Object-Detector
Digital Poster: Custom Image Classifier using Teachable Machine

A project to identify Bottle, Lip Balm and Nothing using Teachable Machine.

Project Overview
I used Google's Teachable Machine to train a custom image classification model that can recognize three classes: Bottle, Lip Balm, and Nothing (no object).

Try It Live!
You can test this model yourself using your webcam or phone camera — just click the link below and point to one of the objects:
🔗 Live Model Link: (https://teachablemachine.withgoogle.com/models/SpK6GY_6a/)

Preview
Here are screenshots showing the AI correctly identifying my objects:
<img width="1366" height="768" alt="Screenshot (88)" src="https://github.com/user-attachments/assets/9c4f62ab-32ea-4589-8658-d149c4f06b5d" />
<img width="1366" height="768" alt="Screenshot (88)" src="https://github.com/user-attachments/assets/1133d8fb-ba22-4371-815f-85efdb7e1c23" />


How it works
I recorded many images of each object — Bottle, Lip Balm, and Nothing — using Teachable Machine.
Each image was labeled with the correct class name so the model could learn from supervised examples.
The AI learned visual patterns from labeled images and can now identify new unseen objects in real time.

Tools Used
Teachable Machine — used for gathering labeled images and training the model
GitHub — used to host this README and share my project
Reflection
🧠 Why This Is Supervised Learning
For each object, I showed the model many pictures and told it the correct label. The AI learned patterns from these examples to correctly identify new ones — including recognising when nothing is present.

“Supervised learning means the AI learns from examples that include both the data and the correct labels.”

Edge Cases: Two Objects at Once
When I hold two objects together (like spectacles and mobile):

The AI predicts 67% spectacles and 32% mobile, showing it is confused.
This happens because the model was trained on single-object images only, so it does not know how to handle multiple objects at the same time.
The AI works best when only one object is shown at a time.
This demonstrates an important point: AI is only as good as the data it is trained on. If unexpected situations occur, like multiple objects, the predictions can be inaccurate.

What I Learned
How AI learns from labeled images to classify real-world objects.
How to train a "Nothing" class to handle empty frames correctly.
How edge cases (multiple objects) expose the limits of training data.
AI is only as good as the data it is trained on — no code required.

You can try the live model and test it with different objects to see how it behaves here: (https://teachablemachine.withgoogle.com/models/SpK6GY_6a/)
