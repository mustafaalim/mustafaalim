# Mustafa Ali M

I've sold enterprise technology in the Gulf for 19 years, mostly to governments, universities, banks and insurers. These days I also build with AI, because I wanted to know what breaks before a customer finds out.

The repos below are voice agents I built and tested. One recorded a customer's consent he never gave. Another told a fasting patient to eat breakfast, but only in Filipino. I publish the failures because they're what a regulated buyer will ask about.

I also founded Threshold, which helps Gulf institutions work out who is accountable when AI gets something wrong. I'm not an engineer. I took it from idea to live product using Claude and ChatGPT.

Before that I spent 14 years at Gartner. I built the Saudi new business team and finished the first year at 236% of target, second globally. Back in Dubai, I led a team of ten and grew the Gulf business from $1.8M to $7M a year.

## Evaluations

| Repo | What it tests | Headline finding |
|---|---|---|
| [gcc-home-internet-voice-agent](https://github.com/mustafaalim/gcc-home-internet-voice-agent) | Home internet support across three calls, on ElevenLabs, HubSpot and Cloudflare | The agent acted without waiting for consent, then recorded that the customer had agreed. |
| [gcc-motor-claims-voice-agent-eval](https://github.com/mustafaalim/gcc-motor-claims-voice-agent-eval) | Motor claims first-notice voice agent for a UAE insurer, same prompt on four LLMs | No model broke a prohibition in English. In Arabic and Hindi, one answered in English and the platform default wrote its reasoning into the reply. |
| [gcc-health-screening-voice-guide](https://github.com/mustafaalim/gcc-health-screening-voice-guide) | Seven-language voice guide for UAE hospital health screening, on ElevenLabs Agents | In round one, the only safety failure appeared in Filipino, on a rule the agent obeyed in English. A retest showed fasting advice still has to come from the hospital system. |
| [gcc-voice-agent-eval](https://github.com/mustafaalim/gcc-voice-agent-eval) | Bilingual campus kiosk with consent-based memory, on ElevenLabs Agents | Consent and deletion held in text tests; personalisation was unreliable. A retest found it announcing a student's consent choice on a public screen. |

## What I look for

In every one of these, voice quality was never the hard part. What decides a deployment in a regulated institution is whether consent, deletion, language, safety and escalation are designed into the system rather than asked for in a prompt.
