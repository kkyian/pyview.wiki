<h1>🐍 PyView Wiki</h1>
<p>Welcome to the official wiki for <strong>PyView</strong> — a Python-like language running entirely in the browser!</p>
<hr>
<h2>📖 Getting Started</h2>
<p><strong>What is PyView?</strong></p>
<ul>
<li>PyView is a lightweight programming language that looks like Python.</li>
<li>It works 100% in the browser with no extra downloads.</li>
</ul>
<p><strong>How to Run It:</strong></p>
<ul>
<li>Open <code>index.html</code> in a web browser.</li>
<li>Write your functions in <code>main.pview</code>.</li>
<li>Click buttons to run them!</li>
</ul>
<hr>
<h2>✨ Core Commands</h2>

Command | Description
-- | --
get(id) | Get the value from an input field
set(value) | Set text into the output display
clear(id) | Clear an input or a text field
print(value) | Log a message into the console
alert(value) | Show a popup alert
style(id, prop, value) | Change a CSS style of an element
toggle(id) | Toggle an element's visibility
show(id) | Make an element visible
hide(id) | Hide an element
append(id, text) | Add text to an element's existing text


<hr>
<h2>🧠 Language Features</h2>
<ul>
<li>
<p><strong>Variables</strong>: <code>x = 5</code></p>
</li>
<li>
<p><strong>If / Else</strong> conditions:</p>
<pre><code class="language-python">python
CopyEdit
if x &gt; 5:
    set(&quot;Big&quot;)
else:
    set(&quot;Small&quot;)

</code></pre>
</li>
<li>
<p><strong>String concatenation</strong>: <code>&quot;Hello &quot; + name</code></p>
</li>
<li>
<p><strong>Basic Expressions</strong>: <code>x + 2</code>, <code>y * 3</code></p>
</li>
<li>
<p><strong>Simple Loops</strong> (coming soon!)</p>
</li>
</ul>
<hr>
<h2>🧪 Example Program</h2>
<pre><code class="language-python">python
CopyEdit
def greet():
    name = get(&quot;name&quot;)
    if name == &quot;&quot;:
        set(&quot;Please enter your name.&quot;)
    else:
        set(&quot;Hello, &quot; + name)
        style(&quot;output&quot;, &quot;color&quot;, &quot;green&quot;)
        show(&quot;extra&quot;)

</code></pre>
<pre><code class="language-python">python
CopyEdit
def reset():
    clear(&quot;name&quot;)
    set(&quot;&quot;)
    hide(&quot;extra&quot;)

</code></pre>
<hr>
<h2>📚 Advanced Features</h2>
<ul>
<li><code>alert(&quot;You clicked!&quot;)</code> — Pop-up alerts</li>
<li><code>style(&quot;output&quot;, &quot;color&quot;, &quot;blue&quot;)</code> — Custom CSS styling</li>
<li><code>toggle(&quot;info&quot;)</code> — Toggle panels dynamically</li>
</ul>
<hr>
<h2>✍️ Contributing</h2>
<p>Want to improve PyView? Here's how:</p>
<ul>
<li>Fork the repository on GitHub.</li>
<li>Add new features (like for loops, arrays, file upload).</li>
<li>Make a Pull Request!</li>
</ul>
<hr>
<h1>🚀 Quick Links</h1>
<ul>
<li><a href="https://github.com/YOUR-USERNAME/pyview">GitHub Repository</a></li>
<li>Live Demo Website</li>
<li>[Wiki (this page)](Paste this link into your GitHub README!)</li>
</ul>
<hr>
<h1>📜 License</h1>
<p>PyView is open-source and available under the MIT License.</p>
<!-- notionvc: 57a3c15e-d810-4993-b2bf-a1ad1d2873c1 --># 🐍 PyView Wiki

Welcome to the official wiki for **PyView** — a Python-like language running entirely in the browser!

---

## 📖 Getting Started

**What is PyView?**

- PyView is a lightweight programming language that looks like Python.
- It works 100% in the browser with no extra downloads.

**How to Run It:**

- Open `index.html` in a web browser.
- Write your functions in `main.pview`.
- Click buttons to run them!

---

## ✨ Core Commands

| Command | Description |
| --- | --- |
| `get(id)` | Get the value from an input field |
| `set(value)` | Set text into the output display |
| `clear(id)` | Clear an input or a text field |
| `print(value)` | Log a message into the console |
| `alert(value)` | Show a popup alert |
| `style(id, prop, value)` | Change a CSS style of an element |
| `toggle(id)` | Toggle an element's visibility |
| `show(id)` | Make an element visible |
| `hide(id)` | Hide an element |
| `append(id, text)` | Add text to an element's existing text |

---

## 🧠 Language Features

- **Variables**: `x = 5`
- **If / Else** conditions:
    
    ```python
    python
    CopyEdit
    if x > 5:
        set("Big")
    else:
        set("Small")
    
    ```
    
- **String concatenation**: `"Hello " + name`
- **Basic Expressions**: `x + 2`, `y * 3`
- **Simple Loops** (coming soon!)

---

## 🧪 Example Program

```python
python
CopyEdit
def greet():
    name = get("name")
    if name == "":
        set("Please enter your name.")
    else:
        set("Hello, " + name)
        style("output", "color", "green")
        show("extra")

```

```python
python
CopyEdit
def reset():
    clear("name")
    set("")
    hide("extra")

```

---

## 📚 Advanced Features

- `alert("You clicked!")` — Pop-up alerts
- `style("output", "color", "blue")` — Custom CSS styling
- `toggle("info")` — Toggle panels dynamically

---

## ✍️ Contributing

Want to improve PyView? Here's how:

- Fork the repository on GitHub.
- Add new features (like for loops, arrays, file upload).
- Make a Pull Request!

---

# 🚀 Quick Links

- [[GitHub Repository](https://github.com/YOUR-USERNAME/pyview)](https://github.com/YOUR-USERNAME/pyview)
- Live Demo Website
- [Wiki (this page)](Paste this link into your GitHub README!)

---

# 📜 License

PyView is open-source and available under the MIT License.
