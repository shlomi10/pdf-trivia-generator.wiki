🚀 Getting Started
This guide will help you get the PDF Trivia Generator up and running quickly using Docker.
Prerequisites
Before you begin, ensure you have:

Docker and Docker Compose installed
OpenAI API key ([Get one here](https://platform.openai.com/api-keys))
AWS Account with S3 access (for file storage)
PostgreSQL database (or use Docker Compose setup)

Quick Start with Docker
1. Clone the Repository
bashgit clone https://github.com/shlomi10/pdf-trivia-generator.git
cd pdf-trivia-generator
2. Set Up Environment Variables
Create a .env file in the project root:
env# Required API Keys
OPENAI_API_KEY=your_openai_api_key_here
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key

# Optional Configuration
SECRET_KEY=your_jwt_secret_key_here
ACCESS_TOKEN_EXPIRE_MINUTES=60
AWS_REGION=us-east-1
S3_BUCKET=your_s3_bucket_name
3. Run with Docker Compose
bash# Pull and run the latest image
docker-compose up -d
This will:

Pull the latest image from Docker Hub
Start the application on port 8000
Set up all necessary services

4. Access the Application
Open your web browser and navigate to:
http://localhost:8000
First Steps
1. Create an Account

Click "Register" to create a new account
Fill in your username, email, and password
Click "Register" to complete

2. Upload Your First PDF

Click "Upload" in the navigation
Select a PDF file from your computer
Click "Create a Trivia Game"

3. Play Trivia

Choose the number of questions (3, 5, or 10)
Click "Generate a Trivia Game"
Answer the questions and see your score!

4. View Your Progress

Click "My Scores" to see your trivia history
Track your performance over time

Next Steps

[User Guide](https://github.com/shlomi10/pdf-trivia-generator/wiki/User-Guide) - Learn all features in detail
[Troubleshooting](https://github.com/shlomi10/pdf-trivia-generator/wiki/Troubleshooting) - If you encounter issues
[API Documentation](https://github.com/shlomi10/pdf-trivia-generator/wiki/API-Documentation) - For developers
[Contributing](https://github.com/shlomi10/pdf-trivia-generator/wiki/Contributing-Guide) - Help improve the project

Need Help?

Check the [FAQ](https://github.com/shlomi10/pdf-trivia-generator/wiki/FAQ) for common questions
Open an [Issue](https://github.com/shlomi10/pdf-trivia-generator/issues) for bug reports
Review [Troubleshooting](https://github.com/shlomi10/pdf-trivia-generator/wiki/Troubleshooting) for solutions