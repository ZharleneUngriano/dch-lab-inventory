<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>DCH Laboratory Inventory System</title>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:'Inter',sans-serif;
    background:linear-gradient(135deg,#dbeafe,#f8fafc);
    padding:20px;
    color:#0f172a;
}

h1{
    text-align:center;
    color:#1e3a8a;
    margin-bottom:25px;
    font-size:30px;
    font-weight:700;
}

.dashboard{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:15px;
    margin-bottom:20px;
}

.card{
    background:white;
    padding:20px;
    border-radius:18px;
    box-shadow:0 10px 25px rgba(0,0,0,0.08);
}

.card h3{
    font-size:14px;
    color:#64748b;
    margin-bottom:10px;
}

.card p{
    font-size:28px;
    font-weight:700;
}

.tabs{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:8px;
    margin-bottom:20px;
}

.tabs button{
    border:none;
    padding:10px 14px;
    border-radius:999px;
    cursor:pointer;
    background:#e2e8f0;
    font-weight:600;
    transition:0.2s;
}

.tabs button:hover{
    background:#cbd5e1;
}

.active{
    background:#2563eb !important;
    color:white;
    box-shadow:0 6px 15px rgba(37,99,235,0.35);
}

.box{
    background:white;
    padding:20px;
    border-radius:18px;
    box-shadow:0 10px 25px rgba(0,0,0,0.08);
    margin-bottom:20px;
}

.form-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
    gap:10px;
}

input{
    padding:11px;
    border:1px solid #cbd5e1;
    border-radius:10px;
    outline:none;
    transition:0.2s;
}

input:focus{
    border-color:#2563eb;
    box-shadow:0 0 0 3px rgba(37,99,235,0.15);
}

button{
    border:none;
    padding:11px 15px;
    border-radius:10px;
    cursor:pointer;
    background:#2563eb;
    color:white;
    font-weight:600;
    transition:0.2s;
}

button:hover{
    background:#1d4ed8;
}

.export-btn{
    background:#16a34a;
}

.export-btn:hover{
    background:#15803d;
}

.section{
    background:white;
    padding:20px;
    border-radius:18px;
    margin-top:20px;
    box-shadow:0 10px 25px rgba(0,0,0,0.06);
}

.section h2{
    margin-bottom:15px;
}

.green{
    color:#16a34a;
}

.orange{
    color:#f59e0b;
}

.red{
    color:#ef4444;
}

table{
    width:100%;
    border-collapse:collapse;
    margin-top:10px;
}

th{
    background:#2563eb;
    color:white;
    padding:12px;
    font-size:13px;
}

td{
    padding:12px;
    border-bottom:1px solid #e2e8f0;
    text-align:center;
    font-size:13px;
}

tr:hover{
    background:#f8fafc;
}

.small-btn{
    padding:6px 10px;
    font-size:12px;
    margin-top:5px;
}

.expiring{
    color:#dc2626;
    font-weight:700;
}

@media(max-width:768px){

    body{
        padding:10px;
    }

    h1{
        font-size:22px;
    }

    table{
        font-size:11px;
    }

    th,td{
        padding:8px;
    }

    .form-grid{
        grid-template-columns:1fr;
    }

    input{
        width:100%;
    }
}

</style>
</head>

<body>

<h1>DCH LABORATORY INVENTORY SYSTEM - 2026</h1>

<div class="dashboard">

    <div class="card">
        <h3>Total Items</h3>
        <p id="totalItems">0</p>
    </div>

    <div class="card">
        <h3>Low Stock</h3>
        <p id="lowCount">0</p>
    </div>

    <div class="card">
        <h3>Out of Stock</h3>
        <p id="outCount">0</p>
    </div>

</div>

<div class="tabs" id="monthTabs"></div>

<div class="box">

    <div class="form-grid">

        <input type="text" id="itemName" placeholder="Item Name">

        <input type="number" id="itemQty" placeholder="Quantity">

        <!-- OPTIONAL EXPIRY DATE -->
        <input type="date" id="expiryDate" title="Optional Expiry Date">

        <input type="text" id="itemComment" placeholder="Comments">

        <button id="addBtn">Add Item</button>

        <button class="export-btn" onclick="exportExcel()">
            Export Excel
        </button>

    </div>

    <br>

    <input
    type="text"
    id="searchItem"
    placeholder="Search Item..."
    onkeyup="showItems()">

</div>

<div class="section">

    <h2 class="green">Sufficient Stock</h2>

    <table>

        <tr>
            <th>Item</th>
            <th>Qty</th>
            <th>Expiry</th>
            <th>Comments</th>
            <th>Update</th>
            <th>Action</th>
        </tr>

        <tbody id="goodStock"></tbody>

    </table>

</div>

<div class="section">

    <h2 class="orange">Low Stock</h2>

    <table>

        <tr>
            <th>Item</th>
            <th>Qty</th>
            <th>Expiry</th>
            <th>Comments</th>
            <th>Update</th>
            <th>Action</th>
        </tr>

        <tbody id="lowStock"></tbody>

    </table>

</div>

<div class="section">

    <h2 class="red">Out of Stock</h2>

    <table>

        <tr>
            <th>Item</th>
            <th>Qty</th>
            <th>Expiry</th>
            <th>Comments</th>
            <th>Update</th>
            <th>Action</th>
        </tr>

        <tbody id="outStock"></tbody>

    </table>

</div>

<script>

const months = [
"January 2026",
"February 2026",
"March 2026",
"April 2026",
"May 2026",
"June 2026",
"July 2026",
"August 2026",
"September 2026",
"October 2026",
"November 2026",
"December 2026"
];

let data =
JSON.parse(localStorage.getItem("inventoryData"))
|| {};

let currentMonth =
localStorage.getItem("currentMonth")
|| "January 2026";

months.forEach(m => {

    if(!data[m]){

        data[m] = [];
    }
});

function save(){

    localStorage.setItem(
        "inventoryData",
        JSON.stringify(data)
    );

    localStorage.setItem(
        "currentMonth",
        currentMonth
    );
}

function propagateFrom(index){

    for(let i=index+1;i<months.length;i++){

        let prev = months[i-1];

        let curr = months[i];

        data[curr] =
        JSON.parse(JSON.stringify(data[prev]));
    }

    save();
}

function createTabs(){

    document.getElementById("monthTabs").innerHTML =

    months.map(m =>

    `<button
    class="${m===currentMonth?'active':''}"
    onclick="switchMonth('${m}')">

    ${m}

    </button>`

    ).join("");
}

function switchMonth(m){

    currentMonth = m;

    save();

    createTabs();

    showItems();
}

function addItem(){

    let n =
    document.getElementById("itemName")
    .value.trim();

    let q =
    Number(
        document.getElementById("itemQty")
        .value
    );

    let e =
    document.getElementById("expiryDate")
    .value;

    let c =
    document.getElementById("itemComment")
    .value.trim();

    // EXPIRY DATE IS OPTIONAL
    // ALLOW 0 QUANTITY
if(!n || document.getElementById("itemQty").value === ""){

    alert("Complete required fields.");

    return;
}

    data[currentMonth].push({

        name:n,

        qty:q,

        expiry:e || "N/A",

        comment:c

    });

    let i =
    months.indexOf(currentMonth);

    propagateFrom(i);

    document.getElementById("itemName").value = "";

    document.getElementById("itemQty").value = "";

    document.getElementById("expiryDate").value = "";

    document.getElementById("itemComment").value = "";

    showItems();
}

function adjustQty(index,type){

    let val = Number(

        document.getElementById(type+index)
        .value

    );

    if(isNaN(val) || val <= 0){

        alert("Invalid Input");

        return;
    }

    if(type === "deduct"){

        data[currentMonth][index].qty =

        Math.max(
            0,
            data[currentMonth][index].qty - val
        );

    }else{

        data[currentMonth][index].qty += val;
    }

    let i =
    months.indexOf(currentMonth);

    propagateFrom(i);

    showItems();
}

function deleteItem(i){

    if(confirm("Delete Item?")){

        data[currentMonth].splice(i,1);

        let idx =
        months.indexOf(currentMonth);

        propagateFrom(idx);

        showItems();
    }
}

function editItem(i){

    let newName = prompt(

        "Edit Item Name:",

        data[currentMonth][i].name

    );

    if(newName !== null){

        data[currentMonth][i].name = newName;
    }

    let idx =
    months.indexOf(currentMonth);

    propagateFrom(idx);

    showItems();
}

function editComment(i){

    let newComment = prompt(

        "Enter Comment:",

        data[currentMonth][i].comment || ""

    );

    if(newComment !== null){

        data[currentMonth][i].comment = newComment;
    }

    let idx =
    months.indexOf(currentMonth);

    propagateFrom(idx);

    showItems();
}

function isExpiringSoon(date){

    // IGNORE EMPTY OR N/A
    if(!date || date === "N/A"){

        return false;
    }

    let today = new Date();

    let exp = new Date(date);

    let diff =
    (exp - today)/(1000*60*60*24);

    return diff <= 30;
}

function updateDashboard(){

    let total =
    data[currentMonth].length;

    let low =
    data[currentMonth].filter(
        i => i.qty > 0 && i.qty <= 10
    ).length;

    let out =
    data[currentMonth].filter(
        i => i.qty === 0
    ).length;

    document.getElementById("totalItems")
    .innerText = total;

    document.getElementById("lowCount")
    .innerText = low;

    document.getElementById("outCount")
    .innerText = out;
}

function showItems(){

    let good = "";

    let low = "";

    let out = "";

    let search =
    document.getElementById("searchItem")
    .value.toLowerCase();

    data[currentMonth].forEach((item,i)=>{

        if(
            !item.name
            .toLowerCase()
            .includes(search)
        ) return;

        let expiryClass =
        isExpiringSoon(item.expiry)
        ? 'expiring'
        : '';

        let row = `

        <tr>

            <td>${item.name}</td>

            <td>
                <b>${item.qty}</b>
            </td>

            <td class="${expiryClass}">
                ${item.expiry}
            </td>

            <td>
                ${item.comment || ""}
            </td>

            <td>

                + <input
                type="number"
                id="add${i}"
                style="width:70px;">

                <button
                class="small-btn"
                onclick="adjustQty(${i},'add')">

                Add

                </button>

                <br><br>

                - <input
                type="number"
                id="deduct${i}"
                style="width:70px;">

                <button
                class="small-btn"
                onclick="adjustQty(${i},'deduct')">

                Deduct

                </button>

            </td>

            <td>

                <button
                class="small-btn"
                onclick="editItem(${i})">

                Edit

                </button>

                <br><br>

                <button
                class="small-btn"
                onclick="deleteItem(${i})">

                Delete

                </button>

                <br><br>

                <button
                class="small-btn"
                onclick="editComment(${i})">

                Comment

                </button>

            </td>

        </tr>

        `;

        if(item.qty === 0){

            out += row;

        }else if(item.qty <= 10){

            low += row;

        }else{

            good += row;
        }
    });

    document.getElementById("goodStock")
    .innerHTML = good;

    document.getElementById("lowStock")
    .innerHTML = low;

    document.getElementById("outStock")
    .innerHTML = out;

    updateDashboard();
}

function exportExcel(){

    let csv = "";

    csv += ",," + currentMonth + "\n";

    csv += "ITEM NAME,QUANTITY,EXPIRY DATE,COMMENTS\n";

    data[currentMonth].forEach(item => {

        csv +=
        `${item.name},` +
        `${item.qty},` +
        `${item.expiry},` +
        `"${item.comment || ''}"\n`;

    });

    let blob = new Blob(
        [csv],
        {
            type:"text/csv;charset=utf-8;"
        }
    );

    let link =
    document.createElement("a");

    link.href =
    URL.createObjectURL(blob);

    link.download =
    currentMonth.replace(" ","_") +
    "_Inventory_Report.csv";

    link.click();
}

document.getElementById("addBtn")
.onclick = addItem;

createTabs();

showItems();

</script>

</body>
</html>
