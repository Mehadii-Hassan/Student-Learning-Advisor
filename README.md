<h1 align="center">🎓 Student Learning Advisor AI</h1>

<p align="center">
A fine-tuned <b>FLAN-T5</b> model that gives personalized learning strategies based on a student's learning style, focus habits, and study challenges.
</p>

<hr>

<h2>⚙️ Features</h2>
<ul>
  <li>📚 Fine-tuned on a custom educational dataset</li>
  <li>🧠 Generates study advice for different learner types (visual, auditory, kinesthetic, etc.)</li>
  <li>🤖 Uses <b>FLAN-T5</b> for natural and structured responses</li>
  <li>📊 Dataset easily extendable for larger-scale fine-tuning</li>
</ul>

<hr>

<h2>📂 File Structure</h2>
<pre>
student-learning-advisor-ai/
├── student_learning_advisor.ipynb
├── requirements.txt
├── README.md
</pre>

<hr>

<h2>🚀 Setup Instructions</h2>

<ol>
  <li>Clone the repository</li>
  <pre><code>git clone https://github.com/your-username/student-learning-advisor.git
cd student-learning-advisor-ai</code></pre>

  <li>Install dependencies</li>
  <pre><code>pip install -r requirements.txt</code></pre>

  <li>Run the training script</li>
  <pre><code>python fine_tune_student_advisor.py</code></pre>

  <li>Once trained, test the model responses</li>
  <pre><code>
prompt = "How can a student with ADHD stay focused?"
print(generate_response(prompt))
  </code></pre>
</ol>

<hr>

<h2>🧪 Example Outputs</h2>

<p><b>Input:</b> How should a visual learner study math?</p>
<p><b>Response:</b> Use diagrams, color-coded notes, and visual problem breakdowns.</p>

<p><b>Input:</b> Tips for a student who learns best by doing?</p>
<p><b>Response:</b> Practice with hands-on exercises, simulations, and real-world examples.</p>

<hr>

<h2>🧩 Custom Dataset</h2>

<p>The dataset is stored as a JSONL file:</p>

<pre><code>[
  {"instruction": "How should a visual learner study math?", "response": "Use diagrams, color-coded notes, and visual problem breakdowns."},
  {"instruction": "Tips for a student who learns best by doing?", "response": "Practice with hands-on exercises, simulations, and real-world examples."}
]</code></pre>

<p>You can expand this dataset with more educational prompts to improve performance.</p>

<hr>

<h2>🙌 Credits</h2>
<p>Created by <b>Mehedi Hassan</b> using <b>Hugging Face Transformers</b> and <b>FLAN-T5</b>.</p>
<p align="center">⭐ Star this repo if you find it helpful for your ML learning journey!</p>
