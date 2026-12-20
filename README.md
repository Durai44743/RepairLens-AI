# RepairLens AI

**AI-powered appliance fault detection, diagnosis, and repair guidance.**

RepairLens AI is a planned web and mobile platform that aims to help users understand appliance problems using image, audio, and text-based symptom analysis. It will provide explainable diagnostic guidance and repair recommendations, with appropriate safety warnings and technician escalation for tasks that require professional service.

## Planned capabilities

- Appliance and issue registration
- Image-based visual inspection support
- Audio-based abnormal-sound analysis
- Text-based symptom analysis
- AI-assisted diagnostic reports with uncertainty indicators
- Repair guidance and safety-aware technician escalation
- Repair history and real-time status tracking
- Web and mobile experiences

## Planned technology stack

- Web: React + TypeScript
- Mobile: React Native + Expo
- API: Node.js + Express
- AI service: Python + FastAPI
- Database: MongoDB
- Real-time updates: Socket.IO
- Version control: Git and GitHub

Technology choices may be refined during implementation.

## Repository structure

```text
frontend/          Web application
mobile/            Mobile application
backend/api/       Main backend API
backend/ai-engine/ AI services
database/          Database resources and scripts
docs/              Architecture, diagrams, reports, and journal
tests/             Automated and manual tests
```

## Development status

**Stage:** Project initialization.

See [Development Journal](docs/journal/DEVELOPMENT_JOURNAL.md) for the development log.

## Safety note

AI-generated findings are informational and may be uncertain. The application must not encourage users to open, modify, or repair hazardous electrical, gas, battery, or other high-risk components. Such cases should be escalated to qualified technicians.

## License

A license will be selected before public distribution.
