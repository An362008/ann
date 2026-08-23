<!DOCTYPE html>
<html lang="vi">

<head>
    <meta charset="UTF-8">
    <title>Máy tính hình học</title>

    <style>
        body {
            font-family: Arial;
            background: #eaf2f8;
            text-align: center;
            padding-top: 50px;
        }

        .container {
            background: white;
            width: 450px;
            margin: auto;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 5px 15px gray;
        }

        h1 {
            color: blue;
        }

        button {
            width: 100%;
            padding: 12px;
            margin: 5px;
            font-size: 16px;
            border: none;
            border-radius: 8px;
            background: #2563eb;
            color: white;
            cursor: pointer;
        }

        button:hover {
            background: #1d4ed8;
        }

        input {
            width: 90%;
            padding: 10px;
            margin: 8px;
            font-size: 16px;
        }

        #ketqua {
            margin-top: 20px;
            padding: 15px;
            background: #f1f5f9;
            border-radius: 10px;
        }
    </style>
</head>

<body>

<div class="container">

    <h1>📐 MÁY TÍNH HÌNH HỌC</h1>

    <button onclick="hinhChuNhat()">
        1. Hình chữ nhật
    </button>

    <button onclick="hinhTron()">
        2. Hình tròn
    </button>

    <button onclick="hinhVuong()">
        3. Hình vuông
    </button>

    <div id="nhap"></div>

    <div id="ketqua">
        Hãy chọn một hình.
    </div>

</div>

<script>

function hinhChuNhat() {

    document.getElementById("nhap").innerHTML = `
        <h2>Hình chữ nhật</h2>

        <p>Nhập chiều dài:</p>
        <input type="number" id="cd">

        <p>Nhập chiều rộng:</p>
        <input type="number" id="cr">

        <button onclick="tinhChuNhat()">
            TÍNH
        </button>
    `;
}

function tinhChuNhat() {

    let cd = Number(document.getElementById("cd").value);
    let cr = Number(document.getElementById("cr").value);

    let chuVi = (cd + cr) * 2;
    let dienTich = cd * cr;

    document.getElementById("ketqua").innerHTML = `
        <h3>HÌNH CHỮ NHẬT</h3>

        Chu vi = ${chuVi}
        <br>

        Diện tích = ${dienTich}
    `;
}


function hinhTron() {

    document.getElementById("nhap").innerHTML = `
        <h2>Hình tròn</h2>

        <p>Nhập bán kính:</p>

        <input type="number" id="bk">

        <button onclick="tinhHinhTron()">
            TÍNH
        </button>
    `;
}

function tinhHinhTron() {

    let bk = Number(document.getElementById("bk").value);

    let chuVi = 2 * Math.PI * bk;
    let dienTich = Math.PI * bk * bk;

    document.getElementById("ketqua").innerHTML = `
        <h3>HÌNH TRÒN</h3>

        Chu vi = ${chuVi.toFixed(2)}
        <br>

        Diện tích = ${dienTich.toFixed(2)}
    `;
}


function hinhVuong() {

    document.getElementById("nhap").innerHTML = `
        <h2>Hình vuông</h2>

        <p>Nhập cạnh:</p>

        <input type="number" id="canh">

        <button onclick="tinhHinhVuong()">
            TÍNH
        </button>
    `;
}

function tinhHinhVuong() {

    let canh = Number(document.getElementById("canh").value);

    let chuVi = canh * 4;
    let dienTich = canh * canh;

    document.getElementById("ketqua").innerHTML = `
        <h3>HÌNH VUÔNG</h3>

        Chu vi = ${chuVi}
        <br>

        Diện tích = ${dienTich}
    `;
}

</script>

</body>
</html>
