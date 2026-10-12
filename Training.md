# Training

![Training](images/screenshots/training.jpg)

Teaches a model a person, an object or a style from your own pictures, and produces a new LoRA.

1. **Name** the LoRA. A **trigger word** is made from the name (for example `paper_cranes_zqx`); you can change it.
2. **Model to train on**: SDXL (Diffusers runtime), FLUX.2 [klein] or Krea 2 (MLX runtime).
3. **Pictures**: 10–30 good pictures are enough. Use **Add pictures** or **Add a folder**. With a folder, `.txt`
   files with the same name as a picture are used as its caption. Every caption starts with the trigger word.
   Describe in the captions what is *not* meant to be learned, such as background or clothing.
4. **Preset**: *Quick test* (100 steps), *Standard* (500), *Thorough* (1200). You can also set steps (10–5000),
   resolution (512/768/1024), rank (8/16/32) and learning rate.
5. **Start the training**. First every picture passes the content filter, as results do (*Checking the pictures*,
   with Allow nudity off no nudity at all); your pictures are only looked at, never changed or removed. If one does
   not pass, the training does not start and the panel names the pictures to take out. The captions and the trigger
   word are checked like a prompt. Then the panel shows the phase, step, loss curve and time left. The Mac stays
   awake, and generating is paused during the training.

When it is done, **Compare strengths** opens the new LoRA in the comparison. Rough times on an M2: SDXL about 2.5 s
per step at 768 px, FLUX.2 [klein] 4B about 15 s, 9B about 30 s, Krea 2 about 45 s.
