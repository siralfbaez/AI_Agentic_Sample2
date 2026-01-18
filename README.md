# Create the repo on GitHub first
git init
gh repo create AI_Agentic_Sample2 --public --source=. --remote=origin --push

# Then 
echo "# AI_Agentic_Sample2" >> README.md
# edit some content with nano/vim then
git add README.md
git commit -m "Sample commit"
git branch -M main
# git remote add origin git@github.com:siralfbaez/AI_Agentic_Sample2.git
git push -u origin main

