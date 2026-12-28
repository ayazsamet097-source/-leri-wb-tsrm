# -leri-wb-tsrm
Ödev
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Not Defteri</title>

    <!-- Bootstrap 5 -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        body {
            background-color: #f4f6f9;
        }

        .container {
            max-width: 1000px;
        }

        .header {
            background: linear-gradient(135deg, #2448b8, #5684f2);
            color: white;
            padding: 35px;
            border-radius: 20px;
        }

        .panel, .note-card {
            border: 1px solid #e6eaf1;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.05);
        }

        .note-card {
            background: white;
            height: 100%;
        }

        .note-content {
            white-space: pre-wrap;
            overflow-wrap: anywhere;
        }

        .empty-state {
            border: 2px dashed #ccc;
            border-radius: 15px;
            padding: 40px;
            text-align: center;
        }
    </style>
</head>

<body>

<div class="container py-5">

    <!-- Başlık -->
    <div class="header mb-4">
        <h1>Not Defteri</h1>
        <p>Notlarını kolayca ekle, düzenle ve sil.</p>
        <h5>Toplam Not: <span id="heroCount">0</span></h5>
    </div>

    <!-- Not Ekleme Alanı -->
    <div class="panel bg-white p-4 mb-4">

        <h3 id="formHeading">Yeni Not Oluştur</h3>

        <form id="noteForm">

            <div class="mb-3">
                <label class="form-label">Not Başlığı</label>
                <input
                    type="text"
                    id="noteTitle"
                    class="form-control"
                    placeholder="Not başlığını giriniz"
                    required>
            </div>

            <div class="mb-3">
                <label class="form-label">Not İçeriği</label>
                <textarea
                    id="noteBody"
                    class="form-control"
                    rows="5"
                    placeholder="Notunuzu yazınız"
                    required></textarea>
            </div>

            <button type="submit" class="btn btn-primary" id="saveButton">
                Kaydet
            </button>

            <button type="button" class="btn btn-secondary d-none" id="cancelEdit">
                İptal
            </button>

            <p id="formMessage" class="text-success mt-2"></p>

        </form>
    </div>

    <!-- Notlar Alanı -->
    <div class="d-flex justify-content-between align-items-center mb-3">
        <h3>Notlarım</h3>
        <span id="noteCount" class="badge bg-primary">0 not</span>
    </div>

    <!-- Arama -->
    <input
        type="search"
        id="searchInput"
        class="form-control mb-4"
        placeholder="Notlarda ara...">

    <div class="row g-3" id="notesList"></div>

    <div class="empty-state" id="emptyState">
        <h4>Henüz not yok</h4>
        <p>İlk notunuzu ekleyebilirsiniz.</p>
    </div>

</div>

<script>

// Notların tutulduğu dizi
const notes = [];

let editingId = null;

// HTML elemanları
const form = document.getElementById("noteForm");
const titleInput = document.getElementById("noteTitle");
const bodyInput = document.getElementById("noteBody");
const notesList = document.getElementById("notesList");
const emptyState = document.getElementById("emptyState");
const searchInput = document.getElementById("searchInput");

// Tarih formatı
function formatDate(date) {
    return new Intl.DateTimeFormat("tr-TR", {
        dateStyle: "medium",
        timeStyle: "short"
    }).format(date);
}

// Notları ekrana yazdırma
function renderNotes() {

    const term = searchInput.value.trim().toLocaleLowerCase("tr-TR");

    const filteredNotes = notes.filter(note =>
        note.title.toLocaleLowerCase("tr-TR").includes(term) ||
        note.body.toLocaleLowerCase("tr-TR").includes(term)
    );

    notesList.innerHTML = "";

    document.getElementById("noteCount").textContent =
        notes.length + " not";

    document.getElementById("heroCount").textContent =
        notes.length;

    emptyState.classList.toggle(
        "d-none",
        filteredNotes.length > 0
    );

    if (notes.length > 0 && filteredNotes.length === 0) {
        emptyState.querySelector("h4").textContent =
            "Aramana uygun not bulunamadı";

        emptyState.querySelector("p").textContent =
            "Farklı bir kelime deneyebilirsin.";
    } else {
        emptyState.querySelector("h4").textContent =
            "Henüz not yok";

        emptyState.querySelector("p").textContent =
            "İlk notunu ekleyebilirsin.";
    }

    filteredNotes.forEach(note => {

        const column = document.createElement("div");
        column.className = "col-12 col-md-6 col-lg-4";

        const card = document.createElement("div");
        card.className = "note-card p-3";

        const heading = document.createElement("h5");
        heading.textContent = note.title;

        const content = document.createElement("p");
        content.className = "note-content";
        content.textContent = note.body;

        const date = document.createElement("small");
        date.className = "text-muted";
        date.textContent = formatDate(note.updatedAt);

        const editButton = document.createElement("button");
        editButton.className = "btn btn-warning btn-sm me-2";
        editButton.textContent = "Düzenle";

        editButton.addEventListener("click", () => {
            startEdit(note.id);
        });

        const deleteButton = document.createElement("button");
        deleteButton.className = "btn btn-danger btn-sm";
        deleteButton.textContent = "Sil";

        deleteButton.addEventListener("click", () => {
            deleteNote(note.id);
        });

        card.append(
            heading,
            content,
            date,
            document.createElement("hr"),
            editButton,
            deleteButton
        );

        column.appendChild(card);
        notesList.appendChild(column);

    });
}

// Formu sıfırlama
function resetForm() {

    form.reset();
    editingId = null;

    document.getElementById("formHeading").textContent =
        "Yeni Not Oluştur";

    document.getElementById("saveButton").textContent =
        "Kaydet";

    document.getElementById("cancelEdit").classList.add("d-none");
}

// Not ekleme ve güncelleme
form.addEventListener("submit", function(event) {

    event.preventDefault();

    const title = titleInput.value.trim();
    const body = bodyInput.value.trim();

    if (!title || !body) return;

    if (editingId !== null) {

        const note = notes.find(item => item.id === editingId);

        if (note) {
            note.title = title;
            note.body = body;
            note.updatedAt = new Date();
        }

        document.getElementById("formMessage").textContent =
            "Not güncellendi.";

    } else {

        notes.unshift({
            id: Date.now(),
            title: title,
            body: body,
            createdAt: new Date(),
            updatedAt: new Date()
        });

        document.getElementById("formMessage").textContent =
            "Not başarıyla eklendi.";
    }

    resetForm();
    renderNotes();

});

// Not düzenleme
function startEdit(id) {

    const note = notes.find(item => item.id === id);

    if (!note) return;

    editingId = id;

    titleInput.value = note.title;
    bodyInput.value = note.body;

    document.getElementById("formHeading").textContent =
        "Notu Düzenle";

    document.getElementById("saveButton").textContent =
        "Değişiklikleri Kaydet";

    document.getElementById("cancelEdit").classList.remove("d-none");

    form.scrollIntoView({ behavior: "smooth" });

}

// Not silme
function deleteNote(id) {

    const note = notes.find(item => item.id === id);

    if (!note) return;

    if (!confirm("Bu notu silmek istiyor musunuz?")) {
        return;
    }

    const index = notes.findIndex(item => item.id === id);

    notes.splice(index, 1);

    if (editingId === id) {
        resetForm();
    }

    document.getElementById("formMessage").textContent =
        "Not silindi.";

    renderNotes();

}

// Düzenlemeyi iptal etme
document.getElementById("cancelEdit").addEventListener("click", () => {

    resetForm();

});

// Not arama
searchInput.addEventListener("input", renderNotes);

// İlk açılış
renderNotes();

</script>

</body>
</html>
