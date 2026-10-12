# Pose editor

![Pose editor](images/screenshots/pose.jpg)

Builds pose skeletons (OpenPose: body, hands and face) for the *Pose* control in Text to image.

- **Drag** a point to move it. **⇧-drag** moves the whole person, or only the hand or face that was grabbed. Moving
  a wrist moves its hand; moving the nose moves the face.
- **Double-click** a point to hide it, for example for a hand behind the back. Hidden points are shown dashed, and
  another double-click shows them again.
- **People**: Person 1…n. **Template** offers full-body poses (Standing, T-pose, Arms up, Walking, Running, Sitting,
  Model, Runway, Turning, Bending, Thinking, Kneeling, All fours, Lying, Reclining) and portraits (smiling, hand on
  chin, hands at face, waving, peace sign …). **Add** adds a person with the template, **Apply** gives the selected
  person the template, **Mirror** flips it, **Remove** deletes it.
- **Hands**: Open, Relaxed, Fist, Pointing, Peace, Thumbs up, OK, Flat closed, Index on cheek, Loosely curled.
- **Face**: Neutral, Smile, Open mouth, Surprised, Sad, Eyes closed.
- **Turn and size**: ±15° and ×1.1 / ÷1.1, for the person or the selected part.
- **From a photo**: detects the people in a photo. This needs the Diffusers runtime. *Show the photo* lays the photo
  under the skeletons.
- **Use in Text to image** sends the skeleton as a pose control picture, together with its size. **Save PNG** saves
  it as a file.

Poses work with SD 1.5 (body only), SDXL and FLUX.1. Remove the face of a person whose face will be covered.
