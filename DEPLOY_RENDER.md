# FoodGo deployment on Render

Build Command:
pip install --upgrade pip && pip install -r requirements.txt

Start Command:
python -m flask --app app:create_app create-admin && gunicorn wsgi:app

Required environment variables:
SECRET_KEY
DATABASE_URL=sqlite:///foodgo.db
FLASK_DEBUG=false
APP_BASE_URL=https://your-service.onrender.com
ADMIN_EMAIL
ADMIN_PASSWORD
ADMIN_PHONE
SESSION_COOKIE_SECURE=true

Optional mail variables:
MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USE_TLS=true
MAIL_USERNAME
MAIL_PASSWORD
MAIL_DEFAULT_SENDER

Optional:
GOOGLE_MAPS_API_KEY
