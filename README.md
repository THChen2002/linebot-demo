# LINE Bot Demo

A simple LINE Bot built with Python and Flask that responds with "Hello, LINE Bot!" to any message.

## Prerequisites

- Python 3.7 or higher
- LINE Developer Account
- ngrok (for local development)

## Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd linebot-demo
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Environment Configuration**
   - Copy `.env.example` to `.env`
   - Fill in your LINE Channel credentials:
     ```
     LINE_CHANNEL_SECRET=your_actual_channel_secret
     LINE_CHANNEL_ACCESS_TOKEN=your_actual_access_token
     ```

4. **Get LINE Channel Credentials**
   - Go to [LINE Developers Console](https://developers.line.biz/)
   - Create a new channel or use existing one
   - Get Channel Secret and Channel Access Token from the Basic Settings tab

## Running the Bot

1. **Start the Flask application**
   ```bash
   python app.py
   ```
   The server will start on `http://localhost:5000`

2. **Expose your local server (for development)**
   ```bash
   ngrok http 5000
   ```
   Copy the https URL provided by ngrok

3. **Set Webhook URL in LINE Console**
   - Go to your LINE channel settings
   - Set Webhook URL to: `https://your-ngrok-url.ngrok.io/callback`
   - Enable webhook

## Features

- Responds to any text message with "Hello, LINE Bot!"
- Built with Flask web framework
- Uses official LINE Bot SDK for Python

## Project Structure

```
linebot-demo/
├── app.py              # Main Flask application
├── requirements.txt    # Python dependencies
├── .env.example       # Environment variables template
├── .env              # Your actual environment variables (not in git)
└── README.md         # This file
```

## Deployment

For production deployment, consider using:
- Heroku
- AWS Lambda
- Google Cloud Functions
- Any cloud service that supports Python Flask applications

Make sure to set the environment variables in your deployment platform.