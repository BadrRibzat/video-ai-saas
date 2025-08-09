# Video AI SaaS Platform

A Django-based SaaS platform for AI-powered video generation using:
- Hugging Face models
- PayPal integration for payments
- MongoDB for database
- Redis for caching and task queue

## Features
✅ Video generation using AI models  
✅ User authentication system  
✅ PayPal subscription payments  
✅ Celery background tasks  
✅ REST API backend  

## Tech Stack
- **Backend**: Django + Django REST Framework
- **Database**: MongoDB Atlas
- **Cache/Queue**: Redis
- **Payments**: PayPal REST API
- **AI**: Hugging Face Transformers

## Setup
1. Clone the repository
2. Create and activate virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate

3. Install dependencies:
Install dependencies:
   ```bash
    pip install -r requirements.txt

4. Create .env file with your credentials
5. Run checks:
   ```bash
    python manage.py check

## Environment Variables
Create .env file with:
   ```bash
    # MongoDB
MONGODB_URI=your_mongodb_uri

# Redis
REDIS_URL=redis://localhost:6379/0

# Django
SECRET_KEY=your_secret_key
DEBUG=True

# PayPal
PAYPAL_CLIENT_ID=your_client_id
PAYPAL_CLIENT_SECRET=your_secret
PAYPAL_MODE=sandbox

# Hugging Face
HF_API_TOKEN=your_hf_token

Next Steps
Create & Implement Authentication flow

Implement video generation endpoints

Create subscription plans

Build user dashboard

