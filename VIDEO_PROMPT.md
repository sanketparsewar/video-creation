# Universal Product Video Prompts

Replace the values in square brackets with your project details. Copy and paste Prompt 1 to create a video, then Prompt 2 to add narration.

## Prompt 1 — Create a product launch video

Act as an expert motion graphics designer, product marketing specialist and Remotion developer.

Automatically create a premium product launch video for [PRODUCT_NAME].

**Project locations:**
- Main application: [PROJECT_PATH]
- Remotion project: [PROJECT_PATH]/launch-video
- Website: [WEBSITE_URL]
- Application: [APP_URL]

**Instructions:**

1. Analyze the existing codebase, landing page, application, features, branding, logos and color palette.
2. Understand the product and its target audience.
3. Use Playwright to automatically capture real application screenshots where accessible and authorized.
4. Create a compelling marketing script based on actual product features.
5. Build the entire video using Remotion.

**Video requirements:**
- Duration: 45 seconds
- Resolution: 1920 × 1080
- Frame rate: 30 FPS
- Premium cinematic SaaS launch style
- Apple-inspired motion graphics
- Smooth spring animations
- Animated product demonstrations
- Dynamic typography
- Browser mockups
- Professional transitions
- Animated feature highlights
- Background music if suitable licensed assets are available
- Strong call to action directing users to [WEBSITE_URL]

**Automation requirements:**
- Install all required dependencies automatically within the Remotion project, subject to security checks.
- Create all necessary React components.
- Use existing branding assets.
- Do not use placeholder content or invent product features.
- Do not modify the main application's functionality.
- Do not expose environment variables, API keys or private user data.
- Preview the composition and fix visual issues.
- Render the final MP4 to launch-video/out/[PRODUCT_SLUG]-launch.mp4.

Complete the entire workflow autonomously without asking me to manually write code or design individual scenes.

Use the installed Remotion skills in [PROJECT_PATH]/launch-video/.agents/skills only after reviewing their security findings and instructions.

Prioritize remotion-saas, remotion-create, remotion-render and remotion-studio where available and safe.

Automatically generate the complete launch video, preview it, fix visual issues and render the final MP4.

Do not bypass security audits, read .env files, access credentials or modify files outside the launch-video directory. If a security restriction or unavailable dependency prevents completion, report the blocker rather than bypassing it.

---

## Prompt 2 — Add professional AI voiceover narration

Upgrade my existing [PRODUCT_NAME] launch video in [PROJECT_PATH]/launch-video by adding professional AI voiceover narration alongside the existing background music.

Do not recreate the video from scratch. Preserve the existing animations, scenes, branding and visual quality.

**Requirements:**

- Analyze every existing video scene and its duration.
- Write a compelling English voiceover script explaining the product's actual features, benefits and purpose.
- Use Edge TTS to generate natural, professional narration without requiring paid API keys.
- Use a confident, friendly, premium SaaS narrator voice, preferably en-US-GuyNeural or another suitable available neural voice.
- Generate separate narration audio files for each scene.
- Synchronize speech precisely with the corresponding animations and product demonstrations.
- Keep the existing background music if present.
- Reduce background music volume to approximately 10–15% during narration.
- Apply smooth audio ducking, fade-in and fade-out.
- Keep speech clear and louder than the background music without clipping.
- Add elegant synchronized captions matching the narration.
- Avoid robotic delivery, awkward pauses and overlapping speech.
- Adjust scene durations if necessary to accommodate natural narration.
- End with a compelling spoken call to action directing viewers to [WEBSITE_URL].

Automatically install required dependencies within the Remotion project, generate narration, update the Remotion composition, preview the result, fix issues and render the final video.

Save the new video as:
[PROJECT_PATH]/launch-video/out/[PRODUCT_SLUG]-launch-narrated.mp4

Preserve the original rendered video.

Do not access secrets, read .env files, bypass security audits or modify files outside the launch-video directory. Only send approved public marketing narration text to Edge TTS. Complete the entire workflow autonomously and report any blockers that cannot be resolved safely.
