# 🛡️ CyberShield AI

### Intelligent Cybersecurity Threat Analysis Agent

**Developer:** Eva Abou Harb  
**Institution:** Houston City College  
**Course:** ITAI 2376 – Deep Learning in Artificial Intelligence  
**Project Type:** Process Automation Agent  
**Team:** Individual  
**Version:** 1.0.0

---

## Project Overview

CyberShield AI is an intelligent cybersecurity process automation agent designed to analyze suspicious emails, URLs, and security logs.

The system integrates generative AI, external threat intelligence, reinforcement learning, and agent memory to identify potential cybersecurity threats, assess risk levels, and recommend defensive security actions.

CyberShield AI follows a planning-then-execution architecture that dynamically organizes tasks, monitors execution progress, and adapts to service failures.

## Final Project Deliverables

The following resources provide a complete overview and demonstration of CyberShield AI.

| Deliverable | Description | Access |
|---|---|---|
| Technical Report | System architecture, implementation, evaluation, and safety considerations | [View PDF](./FN_Report_EvaAbouHarb_Individual_ITAI2376.pdf) |
| Demonstration Video | Interactive demonstration of the agent's capabilities and security assessments | [Download MP4](https://github.com/Evaabou20/CyberShield-AI/releases/download/v1.0.0/FN_Demo_EvaAbouHarb_Individual_ITAI2376.mp4) |
| Official Release | CyberShield AI v1.0.0 and release documentation | [View Release](https://github.com/Evaabou20/CyberShield-AI/releases/tag/v1.0.0) |

The demonstration was recorded using a local Windows deployment of the Gradio interface due to temporary availability issues with the Colab sharing service.

## Key Features

- Automated security input classification and validation.
- AI-powered cybersecurity threat analysis.
- VirusTotal domain reputation analysis.
- Google Safe Browsing URL verification.
- Automatic Gemini model fallback.
- Dynamic task planning and sequential execution.
- Q-learning-based defensive action selection.
- Historical assessment storage and retrieval.
- Interactive agent memory dashboard.
- Execution monitoring and status reporting.
- Prompt injection safeguards and defensive security boundaries.
- Error handling and uncertainty management.
- Password-protected Gradio interface.

## Agent Architecture

The system follows a planning-then-execution architecture:

```mermaid
flowchart TD
    A[User Input] --> B[Input Validation]
    B --> C[Input Classification]
    C --> D[Execution Planning]
    D --> E{Standalone URL?}
    E -->|Yes| F[VirusTotal and Google Safe Browsing]
    E -->|No| G[Gemini AI Reasoning]
    F --> G
    G --> H[Risk Determination]
    H --> I[Q-Learning Decision]
    I --> J[Agent Memory]
    J --> K[Final Security Report]
    K --> L[Gradio Interface]
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Google Gemini API | AI-powered threat reasoning |
| VirusTotal API | Domain reputation analysis |
| Google Safe Browsing API | Known URL threat detection |
| NumPy | Reinforcement learning implementation |
| Pandas | Q-table visualization |
| Requests | External API communication |
| JSON | Local agent memory storage |
| Gradio | Interactive user interface |
| Google Colab | Development and execution environment |

## Reinforcement Learning

CyberShield AI implements a single-step Q-learning approach using a simulated reward environment.

The agent trains over 2,000 episodes to learn appropriate defensive actions for different cybersecurity risk levels.

| Risk Level | Recommended Action |
|---|---|
| Low | Monitor |
| Medium | Investigate |
| High | Escalate |
| Unknown | Request more information |

The learned policy recommends defensive actions without automatically executing security interventions.

## Installation and Setup

### 1. Open the Notebook

Open the project in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Evaabou20/CyberShield-AI/blob/main/CyberShield_AI.ipynb)

### 2. Install Dependencies

The notebook includes an installation cell for the required Python libraries.

```bash
pip install google-genai requests numpy pandas gradio
```

### 3. Configure API Credentials

Obtain your own API credentials from the following services:

- [Google AI Studio](https://aistudio.google.com/)
- [VirusTotal](https://www.virustotal.com/)
- [Google Cloud Console](https://console.cloud.google.com/)

Enable the Google Safe Browsing API in your Google Cloud project.

Open the Secrets panel in Google Colab and configure the following variables:

| Secret Name | Description |
|---|---|
| GEMINI_API_KEY | Google Gemini API key |
| VIRUSTOTAL_API_KEY | VirusTotal API key |
| SAFE_BROWSING_API_KEY | Google Safe Browsing API key |
| GRADIO_PASSWORD | User-defined interface password |

Enable notebook access for each secret.

Never hardcode or publicly share API credentials.

### 4. Run the Application

1. Select Runtime > Run all in Google Colab.
2. Wait for the initialization, training, and testing cells to finish.
3. Open the generated Gradio interface link.
4. Log in using the username `cybershield` and your configured GRADIO_PASSWORD.
5. Enter a security input and select Analyze Threat.

The Gradio link is temporary and requires an active Colab runtime.

## Example Inputs

### URL Analysis

```text
https://google.com
```

### Suspicious Email Analysis

```text
URGENT: Verify your password immediately or your account will be deleted.
```

### Security Log Analysis

```text
Failed login attempt from an unknown IP address.
```

The agent generates a structured threat assessment, risk classification, recommended defensive action, execution plan, and assessment status.

## Agent Memory

CyberShield AI stores historical assessment metadata in a local JSON file.

Stored information includes:

- Assessment timestamp.
- Input category.
- Risk level.
- Assessment status.

The interactive dashboard displays total assessments, risk distribution, and completed, incomplete, and uncertain assessments.

Original security inputs are not retained in the agent's memory file.

## Testing and Evaluation

The project was evaluated through functional tests and controlled failure simulations.

Testing covered:

- Input classification and validation.
- Suspicious email and URL analysis.
- Security log analysis.
- External API integration.
- Automatic model fallback.
- External service failure handling.
- Prompt injection resistance.
- Defensive responses to harmful requests.
- Q-learning action selection.
- Agent memory storage and retrieval.
- Gradio interface functionality.

The corrected notebook was also successfully executed in a fresh Google Colab runtime.

These tests demonstrate prototype functionality rather than validated real-world threat detection accuracy.

## Safety and Responsible AI

CyberShield AI incorporates several responsible AI and cybersecurity safeguards:

- Secure credential management using Google Colab Secrets.
- Password authentication for the Gradio interface.
- Input validation and length restrictions.
- Defensive cybersecurity recommendations only.
- Prompt-based safeguards against adversarial instructions.
- Transparent reporting of unavailable services.
- Human verification before acting on assessments.

Users should submit only fictional or sanitized security information because submitted content may be processed by external services.

## Limitations

- AI-generated assessments may contain inaccuracies.
- External APIs are subject to availability and rate limits.
- VirusTotal analysis is limited to domain-level reputation.
- External URL checks apply only to standalone URL inputs.
- Zero threat detections do not guarantee safety.
- Prompt-based safeguards cannot guarantee complete protection.
- Q-learning uses simulated rewards rather than real-world incidents.
- Local memory may be lost when the Colab runtime resets.
- The Gradio public link is temporary.
- Further evaluation with labeled cybersecurity datasets is required.

## Future Improvements

- Expand external threat intelligence sources.
- Extract and analyze URLs from suspicious emails.
- Improve risk classification using labeled datasets.
- Implement persistent and secure memory storage.
- Enhance dashboard visualizations.
- Strengthen adversarial input protection.
- Evaluate performance using real-world cybersecurity scenarios.

## References

- [Google Gemini API Documentation](https://ai.google.dev/gemini-api/docs)
- [VirusTotal API Documentation](https://docs.virustotal.com/reference/overview)
- [Google Safe Browsing Documentation](https://developers.google.com/safe-browsing)
- [Gradio Documentation](https://www.gradio.app/docs)
- [NumPy Documentation](https://numpy.org/doc/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- Sutton, R. S., & Barto, A. G. (2018). Reinforcement Learning: An Introduction (2nd ed.). MIT Press.
- ITAI 2376 – Module 13: AI Agents.

## Author

**Eva Abou Harb**

Artificial Intelligence and Robotics Student  
Houston City College

- [GitHub](https://github.com/Evaabou20)
- [LinkedIn](https://www.linkedin.com/in/eva-abou-harb-339159278/)

---

## Disclaimer

CyberShield AI is an educational cybersecurity decision-support prototype developed for academic purposes. It is not a replacement for professional cybersecurity tools or qualified security analysts.

All assessments require human verification before operational use.

---

*Developed as part of the ITAI 2376 Deep Learning in Artificial Intelligence course at Houston City College, Fall 2026.*
