import os
from github import Github
from github.GithubException import GithubException

# --- CONFIGURATION ---
GITHUB_TOKEN = os.getenv("GITHUB_TOKEN", "your_github_personal_access_token_here")
NEW_REPO_NAME = "Core-Banking-Payment-Gateway"
REPO_DESCRIPTION = "Secure Python core banking backbone connected directly to payment processor APIs."

# Reading the script content from Part 1 dynamically if it exists locally, or falling back
try:
    with open("banking_app.py", "r") as file:
        BANKING_CODE = file.read()
except FileNotFoundError:
    BANKING_CODE = "# Code placeholder for Banking Payment Gateway Utility"

def create_and_push_banking_repo():
    g = Github(GITHUB_TOKEN)
    user = g.get_user()
    
    # 1. Provision New Secure Private Repository
    try:
        print(f"Provisioning private repository: '{NEW_REPO_NAME}'...")
        repo = user.create_repo(
            name=NEW_REPO_NAME,
            description=REPO_DESCRIPTION,
            private=True  # Keeps payment integration backend source code secure
        )
        print(f"🎉 Repository active at: {repo.html_url}")
        
    except GithubException as e:
        if e.status == 422:
            print(f"ℹ️ Repository '{NEW_REPO_NAME}' already exists. Attaching deployment pipeline...")
            repo = user.get_repo(NEW_REPO_NAME)
        else:
            print(f"❌ Failed to build repository: {e}")
            return

    # 2. Deploy Banking Code File to Main Branch
    try:
        print("Pushing 'banking_app.py' codebase to remote main branch...")
        repo.create_file(
            path="banking_app.py",
            message="Initial Commit: Core banking infrastructure with payment gateway",
            content=BANKING_CODE,
            branch="main"
        )
        print("🚀 Banking codebase successfully deployed directly to GitHub!")
        
    except GithubException as e:
        print(f"⚠️ Code push omitted: {e.data.get('message')}")

if __name__ == "__main__":
    if GITHUB_TOKEN == "your_github_personal_access_token_here":
        print("❌ Action required: Set your GITHUB_TOKEN before running deployment tools.")
    else:
        create_and_push_banking_repo()
