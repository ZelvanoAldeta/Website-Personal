<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jadwal Pelajaran Interaktif</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f7f6;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
        }
        h2 { color: #2c3e50; }
        
        /* Gaya Tabel */
        .table-container {
            width: 100%;
            max-width: 800px;
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            margin-bottom: 20px;
        }
        table {
            width: 100%;
            border-collapse: collapse;
        }
        th, td {
            border: 1px solid #ddd;
            padding: 12px;
            text-align: center;
        }
        th {
            background-color: #3498db;
            color: white;
        }
        tr:nth-child(even) { background-color: #f9f9f9; }
        tr:hover { background-color: #f1f1f1; }

        /* Gaya Pencarian */
        .search-section {
            background: #ffffff;
            padding: 15px;
            border-radius: 8px;
            border-left: 5px solid #3498db;
        }
        input {
            padding: 8px;
            border: 1px solid #ccc;
            border-radius: 4px;
        }
        button {
            padding: 8px 15px;
            background-color: #3498db;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }
        button:hover { background-color: #2980b9; }
        #hasil { margin-top: 10px; font-weight: bold; color: #2c3e50; }
    </style>
</head>
<body>

    <h2><i class="fas fa-calendar-alt"></i> Jadwal Pelajaran Mingguan</h2>

    <div class="table-container">
        <table>
            <thead>
                <tr>
                    <th>Waktu</th>
                    <th>Senin</th>
                    <th>Selasa</th>
                    <th>Rabu</th>
                    <th>Kamis</th>
                    <th>Jumat</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>07:30 - 09:00</td>
                    <td>Matematika</td>
                    <td>B. Inggris</td>
                    <td>Fisika</td>
                    <td>Biologi</td>
                    <td>Olahraga</td>
                </tr>
                <tr>
                    <td>09:15 - 10:45</td>
                    <td>Sejarah</td>
                    <td>Kimia</td>
                    <td>Seni Budaya</td>
                    <td>Ekonomi</td>
                    <td>Agama</td>
                </tr>
            </tbody>
        </table>
    </div>

    <div class="search-section">
        <p><strong>Cek Jadwal Hari Ini:</strong></p>
        <input type="text" id="inputHari" placeholder="Masukkan nama hari...">
        <button onclick="cekJadwal()">Cari</button>
        <div id="hasil"></div>
    </div>

    <script>
        const dataJadwal = {
            "Senin": "Matematika, Sejarah",
            "Selasa": "Bahasa Inggris, Kimia",
            "Rabu": "Fisika, Seni Budaya",
            "Kamis": "Biologi, Ekonomi",
            "Jumat": "Olahraga, Agama"
        };

        function cekJadwal() {
            const hari = document.getElementById('inputHari').value.trim();
            const hasilDiv = document.getElementById('hasil');
            
            // Format input agar huruf besar di awal (Capitalize)
            const hariFormatted = hari.charAt(0).toUpperCase() + hari.slice(1).toLowerCase();

            if (dataJadwal[hariFormatted]) {
                hasilDiv.innerHTML = `Jadwal hari ${hariFormatted}: <span style="color:#27ae60">${dataJadwal[hariFormatted]}</span>`;
            } else {
                hasilDiv.innerHTML = `<span style="color:#e74c3c">Hari tidak ditemukan atau libur!</span>`;
            }
        }
    </script>

</body>
</html># Website-Personal
Web
