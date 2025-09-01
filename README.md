# Task 06: Deep Fake Interview

## What This Is
I took my Syracuse Women's Basketball analysis from Task 5 and turned it into an AI-generated interview video. This shows how you can transform data into engaging content using free AI tools.

## What I Did (4 Steps)

**Step 1: Wrote the Story**
- Created interview outline based on Syracuse's 24-8 season
- Key points: Dyaisha Fair (22.2 PPG), team success, AI analysis findings

**Step 2: Made Advanced Prompts** 
- Used Claude to create detailed prompts for AI video tools
- Added context from Task 5 research for authenticity

**Step 3: Created Reference Image**
- Used ChatGPT to generate image prompt
- Generated reference image using Google's latest Nano Banana model
- Created base visual for Google's Veo-3 video model input

**Step 4: Generated Videos**
- Created 3 scenes (8 seconds each - Veo-3 limit)
- Used JSON prompts for better AI compatibility
- Featured Otto the Orange mascot interviewing about team stats

## Files in This Repo

```
generated_videos/          # The actual AI-generated content
├── scene_01_opening.mp4   # Sports anchor intro (8s)
├── scene_02_analysis.mp4  # Otto discusses team stats (8s) 
├── scene_03_insights.mp4  # AI research findings (8s)
└── reference_image.png    # Base image for video generation

scripts/
└── json_prompts.json      # Detailed JSON prompts used for Veo-3

README.md                  # This file
```

## The Interview

![Reference Image](generated_videos/reference_image.png)

**[Scene 1: Opening](generated_videos/scene_01_opening.mp4)**: Sports anchor welcomes Otto the Orange to "Orange News." Mentions Syracuse's 24-8 record, #20 ranking, NCAA tournament run.

**[Scene 2: Analysis](generated_videos/scene_02_analysis.mp4)**: Otto explains what worked - Dyaisha Fair's 22.2 PPG leadership, Alyssa Latham's 7.0 RPG rebounding, team chemistry and pace.

**[Scene 3: Insights](generated_videos/scene_03_insights.mp4)**: Discussion of AI analysis (80% accuracy for $0.02 cost), future strategy recommendations, professional wrap-up.

## Tools Used
- **Google Veo-3**: Video generation (paid model with 1-year free student trial)
- **Google Nano Banana**: Reference image generation (latest model)
- **Claude**: Advanced prompt engineering  
- **ChatGPT**: Script writing and JSON optimization

## What I Learned
- JSON prompts work better than text for AI video models
- 8-second scene limits need creative storytelling
- Reference images keep visual consistency across scenes
- The three scenes aren't perfectly synced and feel like independent videos
- Scene transitions need better prompting and continuity planning for smoother flow
- Data analysis can become engaging interview content
- Google offers 1-year free Veo-3 access for students (normally paid)

## Results
Successfully created a 24-second AI interview featuring Otto the Orange discussing Syracuse Women's Basketball using real statistics from Task 5. The process is documented and reusable for future research.

**Contact**: jrstrome@syr.edu  
**Due**: September 1st reporting via Qualtrics
