# 1. Install Git
sudo apt update
sudo apt install git -y

# 2. Configure Git
git config --global user.name "Your Name"
git config --global user.email "your-email@gmail.com"

# 3. Check Git version
git --version

# 4. Clone repository
git clone https://github.com/USERNAME/git-lab.git

# 5. Enter repository
cd git-lab

# 6. Create a file
echo "This is my first Git experiment" > test.txt

# 7. Check status
git status

# 8. Add files
git add .

# 9. Commit changes
git commit -m "First commit"

# 10. Push changes
git push origin main

# 11. Create and switch to a new branch
git checkout -b feature

# 12. Create a feature file
echo "This is a new feature" > feature.txt

# 13. Add and commit
git add .
git commit -m "Added feature"

# 14. Push feature branch
git push origin feature

# 15. Fetch updates
git fetch origin

# 16. Pull updates
git pull origin main

# 17. Switch to main branch
git checkout main

# 18. Reset last commit (soft reset)
git reset --soft HEAD~1

# 19. Delete local feature branch
git branch -d feature

# 20. Delete remote feature branch
git push origin --delete feature