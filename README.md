
from flask import Flask, request, render_template_string, redirect
import sqlite3
import re

app = Flask(__name__)

def connect_db():
    return sqlite3.connect("database.db")

def create_table():
    con = connect_db()
    cur = con.cursor()

    cur.execute("""
    CREATE TABLE IF NOT EXISTS mobiles(
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        owner TEXT,
        phone TEXT,
        imei TEXT,
        model TEXT,
        colour TEXT,
        location TEXT,
        status TEXT
    )
    """)

    con.commit()
    con.close()

create_table()

@app.route("/")
def home():
    return """
    <h1>Smart Lost and Found Portal</h1>
    <h3>Missing Mobile Phone Recovery System</h3>
    <a href='/lost'>Report Lost Mobile</a><br><br>
    <a href='/found'>Report Found Mobile</a><br><br>
    <a href='/search'>Search Mobile</a>
    """

@app.route("/lost", methods=["GET", "POST"])
def lost():
    if request.method == "POST":
        owner = request.form["owner"]
        phone = request.form["phone"]
        imei = request.form["imei"]
        model = request.form["model"]
        colour = request.form["colour"]
        location = request.form["location"]

        if not re.fullmatch(r"\d{15}", imei):
            return "Enter a valid 15-digit IMEI number"

        con = connect_db()
        con.execute("""
        INSERT INTO mobiles
        (owner,phone,imei,model,colour,location,status)
        VALUES(?,?,?,?,?,?,?)
        """, (owner, phone, imei, model,
              colour, location, "Lost"))

        con.commit()
        con.close()

        return "Lost mobile report submitted successfully!"

    return render_template_string("""
    <h2>Report Lost Mobile</h2>
    <form method="POST">
    Owner Name: <input name="owner" required><br><br>
    Phone Number: <input name="phone" required><br><br>
    IMEI Number: <input name="imei" required><br><br>
    Mobile Model: <input name="model" required><br><br>
    Colour: <input name="colour"><br><br>
    Last Seen Location: <input name="location"><br><br>
    <button type="submit">Submit Report</button>
    </form>
    """)

@app.route("/found", methods=["GET", "POST"])
def found():
    if request.method == "POST":
        owner = request.form["owner"]
        phone = request.form["phone"]
        imei = request.form["imei"]
        model = request.form["model"]
        colour = request.form["colour"]
        location = request.form["location"]

        if not re.fullmatch(r"\d{15}", imei):
            return "Enter a valid 15-digit IMEI number"

        con = connect_db()
        con.execute("""
        INSERT INTO mobiles
        (owner,phone,imei,model,colour,location,status)
        VALUES(?,?,?,?,?,?,?)
        """, (owner, phone, imei, model,
              colour, location, "Found"))

        con.commit()
        con.close()

        return "Found mobile report submitted successfully!"

    return render_template_string("""
    <h2>Report Found Mobile</h2>
    <form method="POST">
    Finder Name: <input name="owner" required><br><br>
    Contact Number: <input name="phone" required><br><br>
    IMEI Number: <input name="imei" required><br><br>
    Mobile Model: <input name="model" required><br><br>
    Colour: <input name="colour"><br><br>
    Found Location: <input name="location"><br><br>
    <button type="submit">Submit Report</button>
    </form>
    """)

@app.route("/search")
def search():
    con = connect_db()
    cur = con.cursor()

    cur.execute("""
    SELECT model, colour, location, status
    FROM mobiles
    ORDER BY id DESC
    """)

    records = cur.fetchall()
    con.close()

    result = "<h2>Mobile Reports</h2>"

    for row in records:
        result += f"""
        <p>
        Model: {row[0]}<br>
        Colour: {row[1]}<br>
        Location: {row[2]}<br>
        Status: {row[3]}
        </p><hr>
        """

    return result

if __name__ == "__main__":
    app.run(debug=True)
