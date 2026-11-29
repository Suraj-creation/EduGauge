<p align="center">
  <img src="docs/readme/project-art.webp" alt="Teacher’s instrument with a gauge and classroom tracking cards" width="220">
</p>

<h1 align="center">EduGauge</h1>

<p align="center"><strong>Explore what a teacher could track and reflect on from one classroom dashboard.</strong></p>

EduGauge is an early Streamlit prototype combining attendance, student-performance views, and teacher collaboration in one Python application. Its interface uses session state and includes an experimental Gemini response helper.

## What to explore

Use the sidebar to move between the sample workflows. The [single-file implementation](edu4%20%281%29.py) contains the page routing, attendance controls, messaging and peer feedback forms, and chart logic.

## Open the prototype

From an activated Python virtual environment, install the [dependencies](requirements.txt) and start Streamlit.

```sh
python -m pip install -r requirements.txt
python -m streamlit run "edu4 (1).py"
```

This snapshot represents an earlier Gemini SDK configuration. AI calls depend on valid local configuration and a supported model. Use sample classroom data when exploring.

## Author

**Sole author** [Suraj Kumar](https://github.com/Suraj-creation).
