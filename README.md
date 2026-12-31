# Machina-Quaerens
Machina Quaerens (Lat.) — seeking machine.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Find an explanation of this, Machina-Quaerens." \
  | uvx machina-quaerens \
    --provider-api-key=sk-proj-... \
    --github-token=ghp_... 
```

Or, with a local pip installation:
```bash
pip install machina-quaerens
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
machina-quaerens multilogue.txt
```
Or:
```bash
machina-quaerens multilogue.txt > output.txt
```
Or:
```bash
machina-quaerens multilogue.txt > tmp && mv tmp multilogue.txt
```
Or:
```bash
cat multilogue.txt new_turn.txt | machina-quaerens
```
Or:
```bash
cat multilogue.txt new_turn.txt | machina-quaerens > tmp && mv tmp multilogue.txt
```
Or: 
```bash
(cat multilogue.txt; echo:"Theodotos: What do you think, Machina-Quaerens?") \
  | machina-quaerens
```
Or:
```bash
cat multilogue.txt new_turn.txt | machina-quaerens > tmp && mv tmp multilogue.txt
```
Or, if you have installed other machines:
```bash
cat multilogue.md | machina-quaerens \
  | summarizing-machine | judging-machine > summary_judgment.md
```

Or use it in your Python code:
```Python
# Python
import machina_quaerens
```
