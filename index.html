<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cleaning Duty Roaster</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f4f6f9;
            color: #333;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            background: #ffffff;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
        }

        header {
            text-align: center;
            margin-bottom: 20px;
        }

        header h1 {
            color: #1e3a8a;
            font-size: 28px;
            margin-bottom: 5px;
            letter-spacing: 0.5px;
        }

        header p {
            color: #64748b;
            font-size: 14px;
        }

        .controls {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            flex-wrap: wrap;
            gap: 10px;
        }

        .month-display {
            font-weight: bold;
            font-size: 16px;
            color: #0f172a;
            background: #e0e7ff;
            padding: 8px 16px;
            border-radius: 6px;
        }

        .btn-group button {
            padding: 8px 14px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-weight: 600;
            font-size: 14px;
            transition: opacity 0.2s;
        }

        .btn-group button:hover {
            opacity: 0.85;
        }

        .btn-nav {
            background-color: #e2e8f0;
            color: #1e293b;
        }

        .btn-print {
            background-color: #2563eb;
            color: #ffffff;
        }

        .btn-reset {
            background-color: #ef4444;
            color: #ffffff;
        }

        .table-wrapper {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            min-width: 800px;
        }

        th, td {
            border: 1px solid #cbd5e1;
            text-align: center;
            vertical-align: middle;
        }

        /* Baris Header (Hari & Tarikh) */
        thead th {
            background-color: #1e40af;
            color: #ffffff;
            padding: 12px 8px;
            width: 12.5%;
        }

        thead th.today-col {
            background-color: #0ea5e9;
        }

        .day-name {
            display: block;
            font-size: 15px;
            font-weight: 700;
            margin-bottom: 4px;
        }

        .day-date {
            display: block;
            font-size: 12px;
            font-weight: 400;
            opacity: 0.9;
        }

        /* Lajur Pertama (Nama Staff) */
        tbody th {
            background-color: #f1f5f9;
            color: #0f172a;
            font-weight: 700;
            font-size: 15px;
            padding: 15px 10px;
            height: 65px;
        }

        /* Kotak Kosong Yang Boleh Diisi */
        tbody td {
            height: 65px;
            padding: 4px;
            background-color: #ffffff;
            transition: background-color 0.2s;
        }

        tbody td:focus-within {
            background-color: #eff6ff;
        }

        tbody td input {
            width: 100%;
            height: 100%;
            border: none;
            background: transparent;
            text-align: center;
            font-size: 14px;
            color: #334155;
            outline: none;
            padding: 5px;
        }

        .staff-input {
            width: 100%;
            border: none;
            background: transparent;
            text-align: center;
            font-weight: 700;
            font-size: 15px;
            color: #0f172a;
            outline: none;
        }

        .status-msg {
            margin-top: 10px;
            font-size: 12px;
            color: #16a34a;
            text-align: right;
            height: 18px;
        }

        @media print {
            body { background: #fff; padding: 0; }
            .container { box-shadow: none; padding: 0; }
            .btn-group, .status-msg { display: none; }
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>Cleaning Duty Roaster</h1>
        <p>Jadual Tugasan Pembersihan Mingguan (Auto-Tarikh &amp; Auto-Simpan)</p>
    </header>

    <div class="controls">
        <div class="month-display" id="currentMonthYear">Memuatkan...</div>
        <div class="btn-group">
            <button class="btn-nav" onclick="changeWeek(-7)">← Minggu Lepas</button>
            <button class="btn-nav" onclick="goToToday()">Minggu Ini</button>
            <button class="btn-nav" onclick="changeWeek(7)">Minggu Depan →</button>
            <button class="btn-print" onclick="window.print()">Cetak</button>
            <button class="btn-reset" onclick="resetTable()">Kosongkan</button>
        </div>
    </div>

    <div class="table-wrapper">
        <table id="rosterTable">
            <thead>
                <tr id="headerRow">
                    <!-- Dijana secara automatik oleh JavaScript -->
                </tr>
            </thead>
            <tbody id="tableBody">
                <!-- 7 baris staff (5 nama + 2 kosong) = Jumlah 8 baris bersama Header -->
            </tbody>
        </table>
    </div>
    <div class="status-msg" id="saveStatus"></div>
</div>

<script>
    const daysName = ['Isnin', 'Selasa', 'Rabu', 'Khamis', 'Jumaat', 'Sabtu', 'Ahad'];
    const monthsName = [
        'Januari', 'Februari', 'Mac', 'April', 'Mei', 'Jun',
        'Julai', 'Ogos', 'September', 'Oktober', 'November', 'Disember'
    ];
    // 5 nama staff + 2 baris kosong tambahan (jumlah 8 baris termasuk header)
    const defaultStaff = ['Silas', 'Joben', 'Willy', 'Alden', 'Aiman', '', ''];

    let currentOffsetDays = 0;

    // Dapatkan tarikh hari Isnin bagi minggu yang dipilih
    function getMonday(offsetDays) {
        const d = new Date();
        d.setDate(d.getDate() + offsetDays);
        const day = d.getDay();
        const diff = d.getDate() - day + (day === 0 ? -6 : 1);
        return new Date(d.setDate(diff));
    }

    // Format kunci penyimpanan unik mengikut tarikh minggu
    function getWeekKey() {
        const monday = getMonday(currentOffsetDays);
        return `roster_${monday.getFullYear()}_${monday.getMonth() + 1}_${monday.getDate()}`;
    }

    function renderTable() {
        const monday = getMonday(currentOffsetDays);
        const today = new Date();
        const headerRow = document.getElementById('headerRow');
        const tableBody = document.getElementById('tableBody');
        const monthDisplay = document.getElementById('currentMonthYear');

        // Papar Bulan & Tahun semasa
        monthDisplay.textContent = `${monthsName[monday.getMonth()]} ${monday.getFullYear()}`;

        // Bina Header Row (Lajur 1: Nama Staff, Lajur 2-8: Isnin - Ahad)
        headerRow.innerHTML = '<th>Nama Staff</th>';
        for (let i = 0; i < 7; i++) {
            const colDate = new Date(monday);
            colDate.setDate(monday.getDate() + i);

            const isToday =
                colDate.getDate() === today.getDate() &&
                colDate.getMonth() === today.getMonth() &&
                colDate.getFullYear() === today.getFullYear();

            const dateStr = `${colDate.getDate()} ${monthsName[colDate.getMonth()].slice(0, 3)}`;
            headerRow.innerHTML += `
                <th class="${isToday ? 'today-col' : ''}">
                    <span class="day-name">${daysName[i]}</span>
                    <span class="day-date">${dateStr}</span>
                </th>
            `;
        }

        // Ambil data tersimpan jika ada
        const savedData = JSON.parse(localStorage.getItem(getWeekKey()) || '{}');

        // Bina 7 baris (1 Header + 7 Baris = 8 Kotak Menegak)
        tableBody.innerHTML = '';
        for (let row = 0; row < 7; row++) {
            const tr = document.createElement('tr');

            // Lajur Pertama: Nama Staff
            const th = document.createElement('th');
            const staffInput = document.createElement('input');
            staffInput.type = 'text';
            staffInput.className = 'staff-input';
            staffInput.value = savedData[`staff_${row}`] !== undefined ? savedData[`staff_${row}`] : defaultStaff[row];
            staffInput.placeholder = '-';
            staffInput.addEventListener('input', () => saveData(`staff_${row}`, staffInput.value));
            th.appendChild(staffInput);
            tr.appendChild(th);

            // Lajur 2 hingga 8 (Kotak Kosong untuk tugasan)
            for (let col = 0; col < 7; col++) {
                const td = document.createElement('td');
                const cellKey = `cell_${row}_${col}`;
                const input = document.createElement('input');
                input.type = 'text';
                input.value = savedData[cellKey] || '';
                input.addEventListener('input', () => saveData(cellKey, input.value));
                td.appendChild(input);
                tr.appendChild(td);
            }

            tableBody.appendChild(tr);
        }
    }

    function saveData(key, value) {
        const weekKey = getWeekKey();
        const savedData = JSON.parse(localStorage.getItem(weekKey) || '{}');
        savedData[key] = value;
        localStorage.setItem(weekKey, JSON.stringify(savedData));

        const status = document.getElementById('saveStatus');
        status.textContent = '✓ Disimpan secara automatik';
        clearTimeout(window.saveTimer);
        window.saveTimer = setTimeout(() => {
            status.textContent = '';
        }, 1500);
    }

    function changeWeek(days) {
        currentOffsetDays += days;
        renderTable();
    }

    function goToToday() {
        currentOffsetDays = 0;
        renderTable();
    }

    function resetTable() {
        if (confirm('Kosongkan semua tugasan untuk minggu ini?')) {
            localStorage.removeItem(getWeekKey());
            renderTable();
        }
    }

    // Mula papar jadual apabila halaman dibuka
    renderTable();
</script>

</body>
</html>
