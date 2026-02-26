# 🎓 Gunicorn Mastery Roadmap - Πλήρεις Τεχνικές Σημειώσεις

## Προετοιμασία Περιβάλλοντος (Ubuntu 22.04)
Πριν τρέξουμε το Gunicorn, δημιουργούμε ένα απομονωμένο περιβάλλον για να αποφύγουμε συγκρούσεις (όπως με τη μεταβλητή `PYTHONPATH` του ROS).

```bash
cd ~/Desktop/gunicorn_test
python3 -m venv myenv
source myenv/bin/activate
pip install gunicorn flask
```

Δημιουργία μιας βασικής εφαρμογής `app.py`:
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return "Gunicorn is working perfectly on Ubuntu!"
```

---

## Μάθημα 1: Η Γέφυρα (WSGI Protocol)
Οι web servers (όπως ο Nginx) μιλούν HTTP, ενώ ο κώδικάς μας είναι σε Python. Η Python δεν μπορεί να διαβάσει απευθείας HTTP requests. Εδώ μπαίνει το **WSGI (Web Server Gateway Interface - PEP 3333)**.

* **Τι κάνει:** Είναι μια αυστηρή προδιαγραφή διεπαφής. Ορίζει πώς ο Gunicorn (WSGI Server) θα μετατρέψει το HTTP request σε ένα Python dictionary (`environ`) και θα το περάσει στην εφαρμογή μας (Flask/Django).
* **Το Entry Point (`app:app`):** * Το *αριστερό* `app` είναι το όνομα του αρχείου (`app.py`).
  * Το *δεξί* `app` είναι το όνομα του Flask αντικειμένου μέσα στο αρχείο. Ο Gunicorn ελέγχει αν αυτό το αντικείμενο είναι "callable" και συμβατό με τους κανόνες του WSGI.

---

## Μάθημα 2: Η Πρώτη Εκκίνηση (CLI & Binding)
Αν τρέξουμε σκέτο `gunicorn app:app`, ο server θα ακούει προεπιλεγμένα στο Loopback Interface (`127.0.0.1:8000`). Αυτό σημαίνει ότι είναι προσβάσιμος μόνο τοπικά μέσα από το laptop.

Για να εκθέσουμε την εφαρμογή στο δίκτυο (για δοκιμές), χρησιμοποιούμε τη σημαία Binding (`-b`):
```bash
gunicorn -b 0.0.0.0:8000 app:app
```
* `0.0.0.0`: Δηλώνει ότι ο Gunicorn θα δεχτεί συνδέσεις από όλες τις διαθέσιμες κάρτες δικτύου (Wi-Fi, Ethernet, κλπ).
* Η διεργασία τρέχει στο foreground. Τερματίζεται ομαλά (graceful shutdown) στέλνοντας το σήμα `SIGINT` με `Ctrl+C`.

---

## Μάθημα 3: Οι Εργάτες (Workers & Concurrency)
Το Gunicorn βασίζεται στο **Pre-Fork Worker Model**, αλληλεπιδρώντας με τον Linux Kernel μέσω της κλήσης `fork()`.

* **Master Process:** Δεν εξυπηρετεί requests. Ο ρόλος του είναι να διαχειρίζεται τα λειτουργικά σήματα και να γεννά/επιβλέπει τα παιδικά processes.
* **Worker Processes (Sync):** Φορτώνουν την εφαρμογή στη μνήμη. Κάθε worker είναι single-threaded και εξυπηρετεί ακριβώς *ένα* request τη φορά, μπλοκάροντας μέχρι να τελειώσει.

**Μαθηματικός Υπολογισμός (Concurrency Formula):**
Επειδή οι web εφαρμογές έχουν συχνά αναμονές (I/O Wait), θέλουμε περισσότερους workers από τους φυσικούς πυρήνες για να κάνουμε context switching.

W = (2 * C) + 1

*(Όπου C = CPU Cores. Ελέγχουμε τα cores στο Ubuntu με την εντολή `nproc`).*

Εκκίνηση με συγκεκριμένους workers (π.χ. 17):
```bash
gunicorn -w 17 -b 0.0.0.0:8000 app:app
```

Επαλήθευση δενδρικής δομής διεργασιών στο σύστημα:
```bash
ps fww -C gunicorn
```

---

## Μάθημα 4: Το Αρχείο Ρυθμίσεων (Config File)
Αντί να γράφουμε τεράστιες εντολές στο τερματικό, ορίζουμε τις παραμέτρους σε ένα αρχείο Python. Το πλεονέκτημα είναι ότι μπορούμε να ενσωματώσουμε λογική (όπως τον δυναμικό υπολογισμό των cores).

Δημιουργούμε το αρχείο `gunicorn.conf.py` στον φάκελο του project:
```python
import multiprocessing

# Network Binding (θα το αλλάξουμε στο Μάθημα 5)
bind = "0.0.0.0:8000"

# Δυναμικός υπολογισμός Workers
workers = multiprocessing.cpu_count() * 2 + 1

# Τύπος worker και όριο αναμονής πριν ο Master τον "σκοτώσει"
worker_class = "sync"
timeout = 120

# Καταγραφή logs στο τερματικό (stdout/stderr)
accesslog = '-'
errorlog = '-'
```

Πλέον, η εκκίνηση γίνεται απλά τρέχοντας:
```bash
gunicorn app:app
```

---

## Μάθημα 5: Unix Sockets vs TCP Ports
Η επικοινωνία μέσω του `0.0.0.0` ή του `127.0.0.1` αναγκάζει τα δεδομένα να περάσουν από το TCP/IP stack του Linux (δημιουργία πακέτων, overhead).

Για μέγιστη απόδοση (μηδενικό network overhead) και ασφάλεια (καμία ανοιχτή θύρα, διαχείριση μέσω file permissions), αντικαθιστούμε το TCP binding με **Unix Domain Sockets (IPC)**.

Αλλάζουμε το `gunicorn.conf.py`:
```python
# Αντικαθιστούμε το bind = "0.0.0.0:8000" με:
bind = "unix:gunicorn.sock"
```

Όταν τρέξουμε ξανά το Gunicorn, θα δημιουργηθεί ένα αρχείο `gunicorn.sock` (τύπου `s` - socket) στον φάκελο του project.

---

## Μάθημα 6: Daemonizing (Systemd Service)
Για να μην κλείνει το Gunicorn όταν κλείνουμε το τερματικό, το μετατρέπουμε σε υπηρεσία συστήματος (system daemon) μέσω του systemd του Ubuntu.

Δημιουργούμε το Unit File:
```bash
sudo nano /etc/systemd/system/gunicorn.service
```

Κώδικας (προσαρμοσμένος για το `myenv` και τον χρήστη `vassil`):
```ini
[Unit]
Description=Gunicorn instance to serve my Flask app
After=network.target

[Service]
User=vassil
Group=www-data
WorkingDirectory=/home/vassil/Desktop/gunicorn_test
Environment="PATH=/home/vassil/Desktop/gunicorn_test/myenv/bin"
ExecStart=/home/vassil/Desktop/gunicorn_test/myenv/bin/gunicorn app:app
Restart=always

[Install]
WantedBy=multi-user.target
```

Εντολές Διαχείρισης:
```bash
# Ενημέρωση του systemd για το νέο αρχείο
sudo systemctl daemon-reload

# Εκκίνηση της υπηρεσίας
sudo systemctl start gunicorn

# Αυτόματη εκκίνηση κατά το boot (reboot) του Ubuntu
sudo systemctl enable gunicorn

# Έλεγχος κατάστασης (πρέπει να γράφει active/running)
sudo systemctl status gunicorn
```
