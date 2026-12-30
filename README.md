# Video Procedure Automation V3

**This application converts instructional videos into PowerPoint procedures in English and Malay, with a dashboard that shows the estimated risk and time for each step.**

Upload a video and select a slide design. TwelveLabs, an online AI service, writes the steps and estimates the risk level and time for each one. You can view the results in charts and download the PowerPoint file. The estimates are saved in a small database, so they can be used again for the same video.

The previous name of this project was VTS Automation Tool. This is the third of three versions, after [V1](https://github.com/Scarlet-Rave/Video-Procedure-Automation-V1) (Malay only) and [V2](https://github.com/Scarlet-Rave/Video-Procedure-Automation-V2) (two languages).

## Screenshots

The screenshots use sample data instead of real AI results. This repository provides the source code only. The application is not hosted for public use.

![The V3 application after processing a sample video](docs/screenshots/app.png)

![Charts showing the risk level and time of each step](docs/screenshots/charts.png)

![Step details in English and Malay](docs/screenshots/steps.png)

## Getting started

**Requirements:** Windows, Python, the Microsoft Access database driver, and a [TwelveLabs](https://www.twelvelabs.io/) API key.

1. Download the project and install the required packages:

   ```bash
   git clone https://github.com/Scarlet-Rave/Video-Procedure-Automation-V3.git
   cd Video-Procedure-Automation-V3
   pip install -r requirements.txt
   ```

2. Create a file called `.env` and add your API key. Do not upload this file to GitHub.

   ```text
   TWELVE_API_KEY=your_api_key_here
   ```

3. Start the application:

   ```bash
   streamlit run app.py
   ```

## Important notes

- **The risk levels are AI estimates, not a safety assessment.** If the application cannot read the AI response, it shows "Low". Do not assume that "Low" means safe.
- The difficulty score is experimental. It mainly follows the order of the steps.
- Videos are sent to TwelveLabs for processing. Only use videos that you have permission to share.
- Each video can be up to 200 MB and 1 hour long, with a resolution of at least 360p.
- Different videos with the same file name will share the same saved results.
- This version is for testing only. It does not verify the security certificate (`verify=False`) when it connects to TwelveLabs.
- The slide templates are sample designs. You can replace them with your own.

## Project structure

| Section | File Location |
| --- | --- |
| Page text and buttons | The top of `app.py` |
| Instructions given to the AI | `ask_for_steps_bilingual` in `app.py` |
| Risk and time estimates | `generate_risk_and_precaution` in `app.py` |
| Charts and step cards | `display_steps_interactive` in `app.py` |
| How the slides are completed | `fill_pptx` in `app.py` |
| Slide designs and their previews | `Templates/` |
| Saved results | `Database/database.accdb` |

When you edit a template, keep the shape names that start with `SECTION:Step`. The application uses these names to place the text correctly.

**Built with:** Python, Streamlit, TwelveLabs, Microsoft Access, scikit-learn, Plotly and python-pptx.
