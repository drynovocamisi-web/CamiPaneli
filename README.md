<!DOCTYPE html>
<html lang="bg">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Система за управление на джамия</title>
    <style>
        :root {
            --primary-color: #2c5e1a;
            --secondary-color: #4a7c2a;
            --light-color: #f5f5f5;
            --dark-color: #333;
            --danger-color: #dc3545;
            --success-color: #28a745;
            --warning-color: #ffc107;
            --info-color: #17a2b8;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f0f0f0;
            color: var(--dark-color);
            line-height: 1.6;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 15px;
        }
        
        header {
            background-color: var(--primary-color);
            color: white;
            padding: 15px 0;
            text-align: center;
            border-radius: 8px 8px 0 0;
        }
        
        .login-container {
            background-color: white;
            padding: 25px;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            max-width: 400px;
            margin: 30px auto;
        }
        
        .login-container h2 {
            margin-bottom: 20px;
            text-align: center;
            color: var(--primary-color);
        }
        
        .form-group {
            margin-bottom: 15px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }
        
        .form-group input, .form-group select {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 16px;
        }
        
        button {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 12px 20px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 16px;
            width: 100%;
            transition: background-color 0.3s;
        }
        
        button:hover {
            background-color: var(--secondary-color);
        }
        
        .btn-secondary {
            background-color: var(--secondary-color);
        }
        
        .btn-danger {
            background-color: var(--danger-color);
        }
        
        .btn-warning {
            background-color: var(--warning-color);
            color: var(--dark-color);
        }
        
        .btn-info {
            background-color: var(--info-color);
        }
        
        .btn-small {
            padding: 6px 12px;
            font-size: 14px;
            width: auto;
        }
        
        .dashboard {
            display: none;
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            overflow: hidden;
        }
        
        .user-info {
            background-color: var(--primary-color);
            color: white;
            padding: 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }
        
        .user-info button {
            width: auto;
            padding: 8px 15px;
            margin-top: 10px;
        }
        
        .tabs {
            display: flex;
            background-color: #eee;
            border-bottom: 1px solid #ddd;
            flex-wrap: wrap;
        }
        
        .tab {
            padding: 12px 15px;
            cursor: pointer;
            border-right: 1px solid #ddd;
            flex-grow: 1;
            text-align: center;
        }
        
        .tab.active {
            background-color: white;
            font-weight: bold;
        }
        
        .tab-content {
            padding: 20px;
            display: none;
        }
        
        .tab-content.active {
            display: block;
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }
        
        table, th, td {
            border: 1px solid #ddd;
        }
        
        th, td {
            padding: 10px;
            text-align: left;
        }
        
        th {
            background-color: #f5f5f5;
        }
        
        .status-paid {
            background-color: #d4edda;
            color: var(--success-color);
            padding: 4px 8px;
            border-radius: 4px;
            font-weight: bold;
        }
        
        .status-pending {
            background-color: #fff3cd;
            color: #856404;
            padding: 4px 8px;
            border-radius: 4px;
            font-weight: bold;
        }
        
        .admin-only {
            background-color: #fff9e6;
            padding: 15px;
            border-radius: 4px;
            margin-top: 20px;
            border-left: 4px solid #ffc107;
        }
        
        .public-only {
            background-color: #e7f3ff;
            padding: 15px;
            border-radius: 4px;
            margin-top: 20px;
            border-left: 4px solid var(--info-color);
        }
        
        .print-btn {
            background-color: var(--secondary-color);
            width: auto;
            margin-top: 10px;
        }
        
        .alert {
            padding: 10px;
            margin-bottom: 15px;
            border-radius: 4px;
        }
        
        .alert-danger {
            background-color: #f8d7da;
            color: var(--danger-color);
            border: 1px solid #f5c6cb;
        }
        
        .alert-success {
            background-color: #d4edda;
            color: var(--success-color);
            border: 1px solid #c3e6cb;
        }
        
        .hidden {
            display: none;
        }
        
        .currency-selector {
            margin-bottom: 15px;
        }
        
        .currency-selector select {
            padding: 8px;
            border-radius: 4px;
            border: 1px solid #ddd;
        }
        
        .summary-cards {
            display: flex;
            gap: 15px;
            margin-top: 20px;
            flex-wrap: wrap;
        }
        
        .summary-card {
            flex: 1;
            min-width: 200px;
            padding: 15px;
            border-radius: 8px;
            text-align: center;
        }
        
        .income-card {
            background: #e7f3ff;
        }
        
        .expense-card {
            background: #ffe7e7;
        }
        
        .net-card {
            background: #f0ffe7;
        }
        
        .reset-section {
            margin-top: 30px;
            padding: 15px;
            background: #fff3cd;
            border-radius: 4px;
            border-left: 4px solid var(--warning-color);
        }
        
        .pagination {
            display: flex;
            justify-content: center;
            margin-top: 20px;
            gap: 5px;
        }
        
        .pagination button {
            width: auto;
            padding: 8px 12px;
        }
        
        .pagination button.active {
            background-color: var(--secondary-color);
            font-weight: bold;
        }
        
        .user-selection {
            margin-bottom: 20px;
        }
        
        .user-stats {
            display: flex;
            gap: 15px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        
        .stat-card {
            flex: 1;
            min-width: 150px;
            padding: 15px;
            border-radius: 8px;
            text-align: center;
            background: white;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }
        
        .checkbox-group {
            display: flex;
            align-items: center;
            margin-bottom: 10px;
        }
        
        .checkbox-group input {
            width: auto;
            margin-right: 10px;
        }
        
        .user-list {
            max-height: 200px;
            overflow-y: auto;
            border: 1px solid #ddd;
            border-radius: 4px;
            padding: 10px;
            margin-bottom: 15px;
        }
        
        /* Mobile Styles */
        @media (max-width: 768px) {
            .container {
                padding: 10px;
            }
            
            .login-container {
                margin: 20px auto;
                padding: 20px;
            }
            
            .tab {
                padding: 10px 8px;
                font-size: 14px;
            }
            
            .tab-content {
                padding: 15px;
            }
            
            th, td {
                padding: 8px 5px;
                font-size: 14px;
            }
            
            .user-info {
                flex-direction: column;
                align-items: flex-start;
            }
            
            .user-info button {
                align-self: flex-end;
            }
            
            .summary-cards, .user-stats {
                flex-direction: column;
            }
            
            .summary-card, .stat-card {
                min-width: 100%;
            }
            
            .btn-small {
                display: block;
                width: 100%;
                margin-bottom: 5px;
            }
        }
        
        @media (max-width: 480px) {
            .tabs {
                flex-direction: column;
            }
            
            .tab {
                border-right: none;
                border-bottom: 1px solid #ddd;
            }
            
            table {
                font-size: 12px;
            }
            
            th, td {
                padding: 6px 3px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Система за управление на джамия - Съвет по управление</h1>
        </header>
        
        <!-- Екран за вход -->
        <div id="loginScreen" class="login-container">
            <h2>Влизане в системата</h2>
            <div id="loginAlert" class="alert alert-danger hidden"></div>
            <div class="form-group">
                <label for="username">Име и фамилия</label>
                <input type="text" id="username" placeholder="Име и фамилия">
            </div>
            <div class="form-group">
                <label for="password">Парола</label>
                <input type="password" id="password" placeholder="Парола">
            </div>
            <button id="loginBtn">Вход</button>
            <p style="margin-top: 15px; text-align: center; font-size: 14px;">
                Бележка: Вашите данни за вход можете да получите от секретаря на съвета.
            </p>
            <!-- TEST HESAPLARI -->
            <div style="margin-top: 20px; padding: 10px; background: #f0f0f0; border-radius: 4px; font-size: 12px;">
                <strong>Test Hesapları:</strong><br>
                Encümenlik2 / 14531 (Sekreter)<br>
                Ahmet Yılmaz / 12345 (Başkan)<br>
                Mehmet Demir / 12345 (Halk)<br>
                Ayşe Kaya / 12345 (Halk)
            </div>
        </div>
        
        <!-- Основен панел -->
        <div id="dashboard" class="dashboard">
            <div class="user-info">
                <span id="userWelcome">Добре дошли, </span>
                <button id="logoutBtn">Изход</button>
            </div>
            
            <div class="tabs">
                <div class="tab active" data-tab="payments">Моите плащания</div>
                <div class="tab" data-tab="donations">Моите дарения</div>
                <div class="tab admin-only-tab" data-tab="membersview">Преглед на всички</div>
                <div class="tab admin-only-tab" data-tab="management">Административен панел</div>
                <div class="tab admin-only-tab" data-tab="bills">Управление на сметки</div>
                <div class="tab admin-only-tab" data-tab="reports">Справки</div>
            </div>
            
            <!-- Раздел за плащания -->
            <div id="payments" class="tab-content active">
                <div class="public-only">
                    <h2>Моите плащания и такси</h2>
                    <p>Тук можете да видите всички ваши плащания и такси към джамията.</p>
                    
                    <div class="user-stats">
                        <div class="stat-card">
                            <h4>Общо платени</h4>
                            <p id="userTotalPaid">0 лв</p>
                        </div>
                        <div class="stat-card">
                            <h4>Чакащи плащания</h4>
                            <p id="userPendingPayments">0</p>
                        </div>
                        <div class="stat-card">
                            <h4>Платени такси</h4>
                            <p id="userPaidCount">0</p>
                        </div>
                    </div>
                    
                    <div class="currency-selector">
                        <label for="paymentCurrency">Валута:</label>
                        <select id="paymentCurrency">
                            <option value="bgn">лв (BGN)</option>
                            <option value="eur">€ (EUR)</option>
                        </select>
                    </div>
                    
                    <table id="paymentsTable">
                        <thead>
                            <tr>
                                <th>Година</th>
                                <th>Вид такса</th>
                                <th>Сума</th>
                                <th>Статус на плащане</th>
                                <th>Дата на плащане</th>
                            </tr>
                        </thead>
                        <tbody>
                            <!-- Ще се попълва чрез JavaScript -->
                        </tbody>
                    </table>
                    <div id="paymentsPagination" class="pagination"></div>
                    <button class="print-btn" onclick="printUserPayments()">Печат на моите плащания</button>
                </div>
            </div>
            
            <!-- Раздел за дарения -->
            <div id="donations" class="tab-content">
                <div class="public-only">
                    <h2>Моите дарения</h2>
                    <p>Тук можете да видите всички ваши дарения към джамията.</p>
                    
                    <div class="user-stats">
                        <div class="stat-card">
                            <h4>Общо дарения</h4>
                            <p id="userTotalDonations">0 лв</p>
                        </div>
                        <div class="stat-card">
                            <h4>Брой дарения</h4>
                            <p id="userDonationsCount">0</p>
                        </div>
                        <div class="stat-card">
                            <h4>Последно дарение</h4>
                            <p id="userLastDonation">-</p>
                        </div>
                    </div>
                    
                    <div class="currency-selector">
                        <label for="donationCurrency">Валута:</label>
                        <select id="donationCurrency">
                            <option value="bgn">лв (BGN)</option>
                            <option value="eur">€ (EUR)</option>
                        </select>
                    </div>
                    
                    <table id="donationsTable">
                        <thead>
                            <tr>
                                <th>Дата</th>
                                <th>Вид дарение</th>
                                <th>Сума</th>
                                <th>Описание</th>
                            </tr>
                        </thead>
                        <tbody>
                            <!-- Ще се попълва чрез JavaScript -->
                        </tbody>
                    </table>
                    <div id="donationsPagination" class="pagination"></div>
                    <button class="print-btn" onclick="printUserDonations()">Печат на моите дарения</button>
                </div>
            </div>
            
            <!-- Преглед на всички потребители (само за администратори) -->
            <div id="membersview" class="tab-content">
                <div class="admin-only">
                    <h2>Преглед на всички потребители и техните плащания</h2>
                    <p>Тази секция позволява да се види статуса на плащанията и даренията на всички потребители.</p>
                    
                    <div class="user-selection">
                        <div class="form-group">
                            <label for="selectUser">Изберете потребител:</label>
                            <select id="selectUser">
                                <option value="">-- Изберете потребител --</option>
                                <!-- Ще се попълва чрез JavaScript -->
                            </select>
                        </div>
                    </div>
                    
                    <div id="selectedUserInfo" class="hidden">
                        <h3>Информация за: <span id="selectedUserName"></span></h3>
                        
                        <div class="user-stats">
                            <div class="stat-card">
                                <h4>Общо платени</h4>
                                <p id="selectedUserTotalPaid">0 лв</p>
                            </div>
                            <div class="stat-card">
                                <h4>Чакащи плащания</h4>
                                <p id="selectedUserPendingPayments">0</p>
                            </div>
                            <div class="stat-card">
                                <h4>Общо дарения</h4>
                                <p id="selectedUserTotalDonations">0 лв</p>
                            </div>
                        </div>
                        
                        <h4>Плащания на потребителя</h4>
                        <table id="selectedUserPaymentsTable">
                            <thead>
                                <tr>
                                    <th>Година</th>
                                    <th>Вид такса</th>
                                    <th>Сума</th>
                                    <th>Статус</th>
                                    <th>Дата на плащане</th>
                                </tr>
                            </thead>
                            <tbody>
                                <!-- Ще се попълва чрез JavaScript -->
                            </tbody>
                        </table>
                        
                        <h4>Дарения на потребителя</h4>
                        <table id="selectedUserDonationsTable">
                            <thead>
                                <tr>
                                    <th>Дата</th>
                                    <th>Вид дарение</th>
                                    <th>Сума</th>
                                    <th>Описание</th>
                                </tr>
                            </thead>
                            <tbody>
                                <!-- Ще се попълва чрез JavaScript -->
                            </tbody>
                        </table>
                        
                        <button class="print-btn" onclick="printSelectedUserInfo()">Печат на информацията</button>
                    </div>
                </div>
            </div>
            
            <!-- Административен панел (само за упълномощени лица) -->
            <div id="management" class="tab-content">
                <div class="admin-only">
                    <h2>Административен панел на Съвета</h2>
                    <p>Тази зона е достъпна само за упълномощени членове на съвета.</p>
                    
                    <h3>Операции с членове</h3>
                    <div class="form-group">
                        <label for="memberName">Име на член</label>
                        <input type="text" id="memberName" placeholder="Име и фамилия">
                    </div>
                    <div class="form-group">
                        <label for="memberPassword">Парола</label>
                        <input type="password" id="memberPassword" placeholder="Парола">
                    </div>
                    <div class="form-group">
                        <label for="memberRole">Роля</label>
                        <select id="memberRole">
                            <option value="public">Хора/Общност</option>
                            <option value="member">Член на съвета</option>
                            <option value="secretary">Секретар/Касиер</option>
                            <option value="chairman">Председател</option>
                            <option value="imam">Имам</option>
                        </select>
                    </div>
                    <button id="addMemberBtn">Добави член</button>
                    
                    <h3>Текущи членове</h3>
                    <table id="membersTable">
                        <thead>
                            <tr>
                                <th>Име и фамилия</th>
                                <th>Роля</th>
                                <th>Действие</th>
                            </tr>
                        </thead>
                        <tbody>
                            <!-- Ще се попълва чрез JavaScript -->
                        </tbody>
                    </table>
                    <div id="membersPagination" class="pagination"></div>
                </div>
            </div>
            
            <!-- Управление на сметки (само за упълномощени лица) -->
            <div id="bills" class="tab-content">
                <div class="admin-only">
                    <h2>Управление на сметки и плащания</h2>
                    
                    <h3>Добавяне на сметка/плащане</h3>
                    
                    <div class="form-group">
                        <label for="billUserSelection">Изберете потребител(и):</label>
                        <div class="user-list" id="billUserSelection">
                            <!-- Users will be populated here -->
                        </div>
                        <div class="checkbox-group">
                            <input type="checkbox" id="selectAllUsers">
                            <label for="selectAllUsers">Изберете всички потребители</label>
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label for="billType">Вид сметка/плащане</label>
                        <select id="billType">
                            <option value="yearly_fee">Годишна такса</option>
                            <option value="electricity">Електричество</option>
                            <option value="water">Вода</option>
                            <option value="heating">Отопление</option>
                            <option value="maintenance">Поддръжка</option>
                            <option value="donation">Дарение</option>
                            <option value="other">Други</option>
                        </select>
                    </div>
                    
                    <div class="form-group">
                        <label for="billAmount">Сума</label>
                        <input type="number" id="billAmount" placeholder="Сума" step="0.01">
                    </div>
                    
                    <div class="form-group">
                        <label for="billCurrency">Валута:</label>
                        <select id="billCurrency">
                            <option value="bgn">лв (BGN)</option>
                            <option value="eur">€ (EUR)</option>
                        </select>
                    </div>
                    
                    <div class="form-group">
                        <label for="billYear">Година (за годишна такса)</label>
                        <input type="number" id="billYear" placeholder="Година" value="2024" min="2020" max="2030">
                    </div>
                    
                    <div class="form-group">
                        <label for="billDate">Дата</label>
                        <input type="date" id="billDate">
                    </div>
                    
                    <div class="form-group">
                        <label for="billDescription">Описание</label>
                        <input type="text" id="billDescription" placeholder="Описание">
                    </div>
                    
                    <button id="addBillBtn">Добави сметка/плащане</button>
                    
                    <h3>Списък със сметки и плащания</h3>
                    <table id="billsTable">
                        <thead>
                            <tr>
                                <th>Потребител</th>
                                <th>Вид</th>
                                <th>Сума</th>
                                <th>Година</th>
                                <th>Дата</th>
                                <th>Описание</th>
                                <th>Статус</th>
                                <th>Действие</th>
                            </tr>
                        </thead>
                        <tbody>
                            <!-- Ще се попълва чрез JavaScript -->
                        </tbody>
                    </table>
                    <div id="billsPagination" class="pagination"></div>
                </div>
            </div>
            
            <!-- Раздел за справки (само за упълномощени лица) -->
            <div id="reports" class="tab-content">
                <div class="admin-only">
                    <h2>Справки</h2>
                    
                    <h3>Справка за приходи и разходи</h3>
                    <div class="form-group">
                        <label for="reportPeriod">Период</label>
                        <select id="reportPeriod">
                            <option value="monthly">Месечна</option>
                            <option value="quarterly">Тримесечна</option>
                            <option value="yearly">Годишна</option>
                        </select>
                    </div>
                    <button id="generateReportBtn">Генерирай справка</button>
                    
                    <div id="reportResult">
                        <!-- Резултатите от справката ще се показват тук -->
                    </div>
                    
                    <h3>Обобщена информация</h3>
                    <div class="summary-cards">
                        <div class="summary-card income-card">
                            <h4>Общ приход</h4>
                            <p id="totalIncome">0 лв</p>
                        </div>
                        <div class="summary-card expense-card">
                            <h4>Общ разход</h4>
                            <p id="totalExpense">0 лв</p>
                        </div>
                        <div class="summary-card net-card">
                            <h4>Нето състояние</h4>
                            <p id="netStatus">0 лв</p>
                        </div>
                    </div>
                    
                    <div class="reset-section">
                        <h3>Нулиране на системата</h3>
                        <p>Внимание: Това действие ще изтрие всички данни и ще върне системата в първоначално състояние. Това действие е необратимо!</p>
                        <button id="resetSystemBtn" class="btn-danger">Нулирай системата</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // DÜZELTİLMİŞ KULLANICI VERİLERİ
        let users = [
            { id: 1, username: "Encümenlik2", password: "14531", role: "secretary", name: "Encümen Sekreteri" },
            { id: 2, username: "Ahmet Yılmaz", password: "12345", role: "chairman", name: "Ahmet Yılmaz" },
            { id: 3, username: "Mehmet Demir", password: "12345", role: "public", name: "Mehmet Demir" },
            { id: 4, username: "Ayşe Kaya", password: "12345", role: "public", name: "Ayşe Kaya" }
        ];
        
        // Данни за плащания - Şimdi her ödeme bir kullanıcıya bağlı
        let payments = [
            { id: 1, userId: 3, year: 2023, type: "Годишна такса", amount: 500, currency: "bgn", status: "Платена", date: "15.01.2023", description: "Годишна такса за 2023" },
            { id: 2, userId: 3, year: 2023, type: "Дарение за ток", amount: 200, currency: "bgn", status: "Платена", date: "20.03.2023", description: "Дарение за електричество" },
            { id: 3, userId: 3, year: 2024, type: "Годишна такса", amount: 600, currency: "bgn", status: "Чакаща", date: "", description: "Годишна такса за 2024" },
            { id: 4, userId: 3, year: 2024, type: "Дарение за вода", amount: 150, currency: "bgn", status: "Платена", date: "10.02.2024", description: "Дарение за вода" },
            { id: 5, userId: 4, year: 2023, type: "Годишна такса", amount: 500, currency: "bgn", status: "Платена", date: "10.01.2023", description: "Годишна такса за 2023" },
            { id: 6, userId: 4, year: 2024, type: "Годишна такса", amount: 600, currency: "bgn", status: "Чакаща", date: "", description: "Годишна такса за 2024" },
            { id: 7, userId: 4, year: 2024, type: "Дарение за поддръжка", amount: 300, currency: "bgn", status: "Платена", date: "15.03.2024", description: "Дарение за поддръжка" }
        ];
        
        // Данни за дарения - Şimdi her bağış bir kullanıcıya bağlı
        let donations = [
            { id: 1, userId: 3, date: "15.01.2023", type: "Фитра", amount: 250, currency: "bgn", description: "Фитра за Рамазан" },
            { id: 2, userId: 3, date: "20.03.2023", type: "Зекят", amount: 1500, currency: "bgn", description: "Годишен зекят" },
            { id: 3, userId: 3, date: "10.02.2024", type: "Курбан", amount: 3000, currency: "bgn", description: "Дарение за курбан" },
            { id: 4, userId: 3, date: "05.05.2024", type: "Общо дарение", amount: 500, currency: "bgn", description: "Подобряване на джамията" },
            { id: 5, userId: 4, date: "12.01.2023", type: "Фитра", amount: 250, currency: "bgn", description: "Фитра за Рамазан" },
            { id: 6, userId: 4, date: "18.03.2023", type: "Зекят", amount: 1200, currency: "bgn", description: "Годишен зекят" },
            { id: 7, userId: 4, date: "05.02.2024", type: "Курбан", amount: 2500, currency: "bgn", description: "Дарение за курбан" }
        ];
        
        // Данни за сметки
        let bills = [
            { id: 1, type: "electricity", amount: 850, currency: "bgn", date: "2024-01-15", description: "Сметка за ток за януари", status: "Платена" },
            { id: 2, type: "water", amount: 320, currency: "bgn", date: "2024-01-10", description: "Сметка за вода за януари", status: "Платена" },
            { id: 3, type: "heating", amount: 1250, currency: "bgn", date: "2024-02-05", description: "Сметка за отопление за февруари", status: "Чакаща" },
            { id: 4, type: "maintenance", amount: 2000, currency: "bgn", date: "2024-01-20", description: "Поддръжка на отоплителна система", status: "Платена" }
        ];
        
        // Курс на валутите (примерни стойности)
        const exchangeRates = {
            bgn: 1,
            eur: 0.51
        };
        
        // DOM елементи
        const loginScreen = document.getElementById('loginScreen');
        const dashboard = document.getElementById('dashboard');
        const loginBtn = document.getElementById('loginBtn');
        const logoutBtn = document.getElementById('logoutBtn');
        const loginAlert = document.getElementById('loginAlert');
        const userWelcome = document.getElementById('userWelcome');
        const tabs = document.querySelectorAll('.tab');
        const tabContents = document.querySelectorAll('.tab-content');
        const adminOnlyTabs = document.querySelectorAll('.admin-only-tab');
        const resetSystemBtn = document.getElementById('resetSystemBtn');
        const selectUser = document.getElementById('selectUser');
        const selectedUserInfo = document.getElementById('selectedUserInfo');
        const addMemberBtn = document.getElementById('addMemberBtn');
        const addBillBtn = document.getElementById('addBillBtn');
        const generateReportBtn = document.getElementById('generateReportBtn');
        const billUserSelection = document.getElementById('billUserSelection');
        const selectAllUsers = document.getElementById('selectAllUsers');
        
        let currentUser = null;
        let currentCurrency = 'bgn';
        let nextId = {
            users: 5,
            payments: 8,
            donations: 8,
            bills: 5
        };
        
        // Sayfalama ayarları
        const itemsPerPage = 10;
        let currentPage = {
            payments: 1,
            donations: 1,
            members: 1,
            bills: 1
        };
        
        // Функция за конвертиране на валута
        function convertCurrency(amount, fromCurrency, toCurrency) {
            if (fromCurrency === toCurrency) return amount;
            return amount * exchangeRates[toCurrency] / exchangeRates[fromCurrency];
        }
        
        // Функция за форматиране на парична сума
        function formatCurrency(amount, currency) {
            const convertedAmount = convertCurrency(amount, 'bgn', currency);
            if (currency === 'bgn') {
                return `${convertedAmount.toFixed(2)} лв`;
            } else {
                return `€${convertedAmount.toFixed(2)}`;
            }
        }
        
        // Kullanıcının kendi ödemelerini getir
        function getUserPayments(userId) {
            return payments.filter(payment => payment.userId === userId);
        }
        
        // Kullanıcının kendi bağışlarını getir
        function getUserDonations(userId) {
            return donations.filter(donation => donation.userId === userId);
        }
        
        // Kullanıcı istatistiklerini hesapla
        function calculateUserStats(userId) {
            const userPayments = getUserPayments(userId);
            const userDonations = getUserDonations(userId);
            
            const totalPaid = userPayments
                .filter(p => p.status === 'Платена')
                .reduce((sum, payment) => sum + payment.amount, 0);
                
            const pendingPayments = userPayments
                .filter(p => p.status === 'Чакаща').length;
                
            const paidCount = userPayments
                .filter(p => p.status === 'Платена').length;
                
            const totalDonations = userDonations
                .reduce((sum, donation) => sum + donation.amount, 0);
                
            const donationsCount = userDonations.length;
            
            const lastDonation = userDonations.length > 0 
                ? userDonations[userDonations.length - 1].date 
                : '-';
            
            return {
                totalPaid,
                pendingPayments,
                paidCount,
                totalDonations,
                donationsCount,
                lastDonation
            };
        }
        
        // Fatura yönetimi için kullanıcı listesini doldur
        function loadBillUserSelection() {
            billUserSelection.innerHTML = '';
            
            users.forEach(user => {
                if (user.role === 'public') {
                    const checkboxGroup = document.createElement('div');
                    checkboxGroup.className = 'checkbox-group';
                    
                    const checkbox = document.createElement('input');
                    checkbox.type = 'checkbox';
                    checkbox.id = `user-${user.id}`;
                    checkbox.value = user.id;
                    
                    const label = document.createElement('label');
                    label.htmlFor = `user-${user.id}`;
                    label.textContent = `${user.name} (${user.role})`;
                    
                    checkboxGroup.appendChild(checkbox);
                    checkboxGroup.appendChild(label);
                    billUserSelection.appendChild(checkboxGroup);
                }
            });
        }
        
        // Tüm kullanıcıları seç/deseç
        function toggleSelectAllUsers() {
            const checkboxes = billUserSelection.querySelectorAll('input[type="checkbox"]');
            checkboxes.forEach(checkbox => {
                checkbox.checked = selectAllUsers.checked;
            });
        }
        
        // Seçili kullanıcıları al
        function getSelectedUsers() {
            const checkboxes = billUserSelection.querySelectorAll('input[type="checkbox"]');
            const selectedUsers = [];
            
            checkboxes.forEach(checkbox => {
                if (checkbox.checked) {
                    selectedUsers.push(parseInt(checkbox.value));
                }
            });
            
            return selectedUsers;
        }
        
        // Sayfalama fonksiyonu
        function paginateData(data, page, itemsPerPage) {
            const startIndex = (page - 1) * itemsPerPage;
            const endIndex = startIndex + itemsPerPage;
            return {
                data: data.slice(startIndex, endIndex),
                totalPages: Math.ceil(data.length / itemsPerPage),
                currentPage: page
            };
        }
        
        // Sayfalama butonlarını oluştur
        function createPagination(totalPages, currentPage, paginationContainer, pageType) {
            paginationContainer.innerHTML = '';
            
            if (totalPages <= 1) return;
            
            // Önceki butonu
            if (currentPage > 1) {
                const prevBtn = document.createElement('button');
                prevBtn.textContent = '←';
                prevBtn.onclick = () => {
                    currentPage[pageType] = currentPage - 1;
                    if (pageType === 'payments') loadPayments();
                    if (pageType === 'donations') loadDonations();
                    if (pageType === 'members') loadMembers();
                    if (pageType === 'bills') loadBills();
                };
                paginationContainer.appendChild(prevBtn);
            }
            
            // Sayfa butonları
            for (let i = 1; i <= totalPages; i++) {
                const pageBtn = document.createElement('button');
                pageBtn.textContent = i;
                pageBtn.classList.toggle('active', i === currentPage);
                pageBtn.onclick = () => {
                    currentPage[pageType] = i;
                    if (pageType === 'payments') loadPayments();
                    if (pageType === 'donations') loadDonations();
                    if (pageType === 'members') loadMembers();
                    if (pageType === 'bills') loadBills();
                };
                paginationContainer.appendChild(pageBtn);
            }
            
            // Sonraki butonu
            if (currentPage < totalPages) {
                const nextBtn = document.createElement('button');
                nextBtn.textContent = '→';
                nextBtn.onclick = () => {
                    currentPage[pageType] = currentPage + 1;
                    if (pageType === 'payments') loadPayments();
                    if (pageType === 'donations') loadDonations();
                    if (pageType === 'members') loadMembers();
                    if (pageType === 'bills') loadBills();
                };
                paginationContainer.appendChild(nextBtn);
            }
        }
        
        // Kullanıcı seçim listesini doldur
        function loadUserSelection() {
            selectUser.innerHTML = '<option value="">-- Изберете потребител --</option>';
            
            users.forEach(user => {
                const option = document.createElement('option');
                option.value = user.id;
                option.textContent = `${user.name} (${user.role})`;
                selectUser.appendChild(option);
            });
        }
        
        // Seçilen kullanıcının bilgilerini göster
        function loadSelectedUserInfo() {
            const userId = parseInt(selectUser.value);
            if (!userId) {
                selectedUserInfo.classList.add('hidden');
                return;
            }
            
            const user = users.find(u => u.id === userId);
            if (!user) return;
            
            document.getElementById('selectedUserName').textContent = user.name;
            
            const stats = calculateUserStats(userId);
            
            document.getElementById('selectedUserTotalPaid').textContent = formatCurrency(stats.totalPaid, 'bgn');
            document.getElementById('selectedUserPendingPayments').textContent = stats.pendingPayments;
            document.getElementById('selectedUserTotalDonations').textContent = formatCurrency(stats.totalDonations, 'bgn');
            
            // Ödemeleri yükle
            const userPayments = getUserPayments(userId);
            const paymentsTable = document.querySelector('#selectedUserPaymentsTable tbody');
            paymentsTable.innerHTML = '';
            
            userPayments.forEach(payment => {
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>${payment.year}</td>
                    <td>${payment.type}</td>
                    <td>${formatCurrency(payment.amount, 'bgn')}</td>
                    <td><span class="status-${payment.status === 'Платена' ? 'paid' : 'pending'}">${payment.status}</span></td>
                    <td>${payment.date}</td>
                `;
                paymentsTable.appendChild(row);
            });
            
            // Bağışları yükle
            const userDonations = getUserDonations(userId);
            const donationsTable = document.querySelector('#selectedUserDonationsTable tbody');
            donationsTable.innerHTML = '';
            
            userDonations.forEach(donation => {
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>${donation.date}</td>
                    <td>${donation.type}</td>
                    <td>${formatCurrency(donation.amount, 'bgn')}</td>
                    <td>${donation.description}</td>
                `;
                donationsTable.appendChild(row);
            });
            
            selectedUserInfo.classList.remove('hidden');
        }
        
        // Превключване на раздели
        tabs.forEach(tab => {
            tab.addEventListener('click', () => {
                const tabId = tab.getAttribute('data-tab');
                
                // Деактивиране на всички раздели и съдържание
                tabs.forEach(t => t.classList.remove('active'));
                tabContents.forEach(tc => tc.classList.remove('active'));
                
                // Активиране на избрания раздел и съдържание
                tab.classList.add('active');
                document.getElementById(tabId).classList.add('active');
                
                // Eğer "Tüm Kullanıcılar" sekmesi açılırsa, kullanıcı listesini yükle
                if (tabId === 'membersview') {
                    loadUserSelection();
                }
                
                // Eğer "Fatura Yönetimi" sekmesi açılırsa, kullanıcı seçim listesini yükle
                if (tabId === 'bills') {
                    loadBillUserSelection();
                }
            });
        });
        
        // Функционалност за вход
        loginBtn.addEventListener('click', () => {
            const username = document.getElementById('username').value;
            const password = document.getElementById('password').value;
            
            // Проверка на потребителя
            const user = users.find(u => u.username === username && u.password === password);
            
            if (user) {
                currentUser = user;
                loginScreen.style.display = 'none';
                dashboard.style.display = 'block';
                userWelcome.textContent = `Добре дошли, ${user.name}`;
                
                // Показване/скриване на административните раздели според ролята
                if (user.role === 'public') {
                    adminOnlyTabs.forEach(tab => tab.style.display = 'none');
                } else {
                    adminOnlyTabs.forEach(tab => tab.style.display = 'block');
                }
                
                // Зареждане на данните
                loadPayments();
                loadDonations();
                loadMembers();
                loadBills();
                loadSummary();
                loadUserSelection();
                loadBillUserSelection();
                
                loginAlert.classList.add('hidden');
            } else {
                loginAlert.textContent = 'Невалидно потребителско име или парола!';
                loginAlert.classList.remove('hidden');
            }
        });
        
        // Функционалност за изход
        logoutBtn.addEventListener('click', () => {
            currentUser = null;
            dashboard.style.display = 'none';
            loginScreen.style.display = 'block';
            document.getElementById('username').value = '';
            document.getElementById('password').value = '';
        });
        
        // Зареждане на плащанията
        function loadPayments() {
            const tableBody = document.querySelector('#paymentsTable tbody');
            const currency = document.getElementById('paymentCurrency').value;
            const paginationContainer = document.getElementById('paymentsPagination');
            
            // Sadece mevcut kullanıcının ödemelerini göster
            const userPayments = getUserPayments(currentUser.id);
            const paginatedData = paginateData(userPayments, currentPage.payments, itemsPerPage);
            
            tableBody.innerHTML = '';
            
            paginatedData.data.forEach(payment => {
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>${payment.year}</td>
                    <td>${payment.type}</td>
                    <td>${formatCurrency(payment.amount, currency)}</td>
                    <td><span class="status-${payment.status === 'Платена' ? 'paid' : 'pending'}">${payment.status}</span></td>
                    <td>${payment.date}</td>
                `;
                tableBody.appendChild(row);
            });
            
            // Kullanıcı istatistiklerini güncelle
            const stats = calculateUserStats(currentUser.id);
            document.getElementById('userTotalPaid').textContent = formatCurrency(stats.totalPaid, 'bgn');
            document.getElementById('userPendingPayments').textContent = stats.pendingPayments;
            document.getElementById('userPaidCount').textContent = stats.paidCount;
            
            createPagination(paginatedData.totalPages, currentPage.payments, paginationContainer, 'payments');
        }
        
        // Зареждане на даренията
        function loadDonations() {
            const tableBody = document.querySelector('#donationsTable tbody');
            const currency = document.getElementById('donationCurrency').value;
            const paginationContainer = document.getElementById('donationsPagination');
            
            // Sadece mevcut kullanıcının bağışlarını göster
            const userDonations = getUserDonations(currentUser.id);
            const paginatedData = paginateData(userDonations, currentPage.donations, itemsPerPage);
            
            tableBody.innerHTML = '';
            
            paginatedData.data.forEach(donation => {
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>${donation.date}</td>
                    <td>${donation.type}</td>
                    <td>${formatCurrency(donation.amount, currency)}</td>
                    <td>${donation.description}</td>
                `;
                tableBody.appendChild(row);
            });
            
            // Kullanıcı istatistiklerini güncelle
            const stats = calculateUserStats(currentUser.id);
            document.getElementById('userTotalDonations').textContent = formatCurrency(stats.totalDonations, 'bgn');
            document.getElementById('userDonationsCount').textContent = stats.donationsCount;
            document.getElementById('userLastDonation').textContent = stats.lastDonation;
            
            createPagination(paginatedData.totalPages, currentPage.donations, paginationContainer, 'donations');
        }
        
        // Kullanıcının kendi ödemelerini yazdır
        function printUserPayments() {
            const userPayments = getUserPayments(currentUser.id);
            const printContent = `
                <html>
                <head>
                    <title>Моите плащания - ${currentUser.name}</title>
                    <style>
                        body { font-family: Arial, sans-serif; }
                        table { width: 100%; border-collapse: collapse; }
                        th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
                        th { background-color: #f2f2f2; }
                        .status-paid { background-color: #d4edda; color: #155724; padding: 4px 8px; border-radius: 4px; }
                        .status-pending { background-color: #fff3cd; color: #856404; padding: 4px 8px; border-radius: 4px; }
                    </style>
                </head>
                <body>
                    <h1>Моите плащания - ${currentUser.name}</h1>
                    <table>
                        <thead>
                            <tr>
                                <th>Година</th>
                                <th>Вид такса</th>
                                <th>Сума</th>
                                <th>Статус</th>
                                <th>Дата на плащане</th>
                            </tr>
                        </thead>
                        <tbody>
                            ${userPayments.map(payment => `
                                <tr>
                                    <td>${payment.year}</td>
                                    <td>${payment.type}</td>
                                    <td>${formatCurrency(payment.amount, 'bgn')}</td>
                                    <td><span class="status-${payment.status === 'Платена' ? 'paid' : 'pending'}">${payment.status}</span></td>
                                    <td>${payment.date}</td>
                                </tr>
                            `).join('')}
                        </tbody>
                    </table>
                    <p>Общо платени: ${formatCurrency(userPayments.filter(p => p.status === 'Платена').reduce((sum, p) => sum + p.amount, 0), 'bgn')}</p>
                    <p>Чакащи плащания: ${userPayments.filter(p => p.status === 'Чакаща').length}</p>
                </body>
                </html>
            `;
            
            const printWindow = window.open('', '_blank');
            printWindow.document.write(printContent);
            printWindow.document.close();
            printWindow.print();
        }
        
        // Kullanıcının kendi bağışlarını yazdır
        function printUserDonations() {
            const userDonations = getUserDonations(currentUser.id);
            const printContent = `
                <html>
                <head>
                    <title>Моите дарения - ${currentUser.name}</title>
                    <style>
                        body { font-family: Arial, sans-serif; }
                        table { width: 100%; border-collapse: collapse; }
                        th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
                        th { background-color: #f2f2f2; }
                    </style>
                </head>
                <body>
                    <h1>Моите дарения - ${currentUser.name}</h1>
                    <table>
                        <thead>
                            <tr>
                                <th>Дата</th>
                                <th>Вид дарение</th>
                                <th>Сума</th>
                                <th>Описание</th>
                            </tr>
                        </thead>
                        <tbody>
                            ${userDonations.map(donation => `
                                <tr>
                                    <td>${donation.date}</td>
                                    <td>${donation.type}</td>
                                    <td>${formatCurrency(donation.amount, 'bgn')}</td>
                                    <td>${donation.description}</td>
                                </tr>
                            `).join('')}
                        </tbody>
                    </table>
                    <p>Общо дарения: ${formatCurrency(userDonations.reduce((sum, d) => sum + d.amount, 0), 'bgn')}</p>
                    <p>Брой дарения: ${userDonations.length}</p>
                </body>
                </html>
            `;
            
            const printWindow = window.open('', '_blank');
            printWindow.document.write(printContent);
            printWindow.document.close();
            printWindow.print();
        }
        
        // Seçilen kullanıcının bilgilerini yazdır
        function printSelectedUserInfo() {
            const userId = parseInt(selectUser.value);
            if (!userId) return;
            
            const user = users.find(u => u.id === userId);
            const userPayments = getUserPayments(userId);
            const userDonations = getUserDonations(userId);
            const stats = calculateUserStats(userId);
            
            const printContent = `
                <html>
                <head>
                    <title>Информация за потребител - ${user.name}</title>
                    <style>
                        body { font-family: Arial, sans-serif; }
                        table { width: 100%; border-collapse: collapse; margin-bottom: 20px; }
                        th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
                        th { background-color: #f2f2f2; }
                        .status-paid { background-color: #d4edda; color: #155724; padding: 4px 8px; border-radius: 4px; }
                        .status-pending { background-color: #fff3cd; color: #856404; padding: 4px 8px; border-radius: 4px; }
                        .stats { display: flex; gap: 15px; margin-bottom: 20px; }
                        .stat-card { flex: 1; padding: 15px; border-radius: 8px; background: #f8f9fa; text-align: center; }
                    </style>
                </head>
                <body>
                    <h1>Информация за потребител - ${user.name}</h1>
                    
                    <div class="stats">
                        <div class="stat-card">
                            <h4>Общо платени</h4>
                            <p>${formatCurrency(stats.totalPaid, 'bgn')}</p>
                        </div>
                        <div class="stat-card">
                            <h4>Чакащи плащания</h4>
                            <p>${stats.pendingPayments}</p>
                        </div>
                        <div class="stat-card">
                            <h4>Общо дарения</h4>
                            <p>${formatCurrency(stats.totalDonations, 'bgn')}</p>
                        </div>
                    </div>
                    
                    <h2>Плащания</h2>
                    <table>
                        <thead>
                            <tr>
                                <th>Година</th>
                                <th>Вид такса</th>
                                <th>Сума</th>
                                <th>Статус</th>
                                <th>Дата на плащане</th>
                            </tr>
                        </thead>
                        <tbody>
                            ${userPayments.map(payment => `
                                <tr>
                                    <td>${payment.year}</td>
                                    <td>${payment.type}</td>
                                    <td>${formatCurrency(payment.amount, 'bgn')}</td>
                                    <td><span class="status-${payment.status === 'Платена' ? 'paid' : 'pending'}">${payment.status}</span></td>
                                    <td>${payment.date}</td>
                                </tr>
                            `).join('')}
                        </tbody>
                    </table>
                    
                    <h2>Дарения</h2>
                    <table>
                        <thead>
                            <tr>
                                <th>Дата</th>
                                <th>Вид дарение</th>
                                <th>Сума</th>
                                <th>Описание</th>
                            </tr>
                        </thead>
                        <tbody>
                            ${userDonations.map(donation => `
                                <tr>
                                    <td>${donation.date}</td>
                                    <td>${donation.type}</td>
                                    <td>${formatCurrency(donation.amount, 'bgn')}</td>
                                    <td>${donation.description}</td>
                                </tr>
                            `).join('')}
                        </tbody>
                    </table>
                </body>
                </html>
            `;
            
            const printWindow = window.open('', '_blank');
            printWindow.document.write(printContent);
            printWindow.document.close();
            printWindow.print();
        }
        
        // Kullanıcı ekleme işlevi
        function addMemberHandler() {
            const name = document.getElementById('memberName').value;
            const password = document.getElementById('memberPassword').value;
            const role = document.getElementById('memberRole').value;
            
            if (name && password) {
                // Yeni kullanıcı ekle
                const newUser = {
                    id: nextId.users++,
                    username: name,
                    password: password,
                    role: role,
                    name: name
                };
                
                users.push(newUser);
                
                loadMembers();
                loadUserSelection();
                loadBillUserSelection();
                
                // Formu temizle
                document.getElementById('memberName').value = '';
                document.getElementById('memberPassword').value = '';
                
                alert('Потребителят е добавен успешно!');
            } else {
                alert('Моля, попълнете всички полета!');
            }
        }
        
        // Fatura/ödeme ekleme işlevi
        function addBillHandler() {
            const selectedUsers = getSelectedUsers();
            const type = document.getElementById('billType').value;
            const amount = parseFloat(document.getElementById('billAmount').value);
            const currency = document.getElementById('billCurrency').value;
            const year = document.getElementById('billYear').value;
            const date = document.getElementById('billDate').value;
            const description = document.getElementById('billDescription').value;
            
            if (selectedUsers.length === 0) {
                alert('Моля, изберете поне един потребител!');
                return;
            }
            
            if (!amount || !date) {
                alert('Моля, попълнете сумата и датата!');
                return;
            }
            
            // Türü Bulgarcaya çevir
            let typeText = '';
            switch(type) {
                case 'yearly_fee': typeText = 'Годишна такса'; break;
                case 'electricity': typeText = 'Електричество'; break;
                case 'water': typeText = 'Вода'; break;
                case 'heating': typeText = 'Отопление'; break;
                case 'maintenance': typeText = 'Поддръжка'; break;
                case 'donation': typeText = 'Дарение'; break;
                default: typeText = 'Други';
            }
            
            // Seçilen her kullanıcı için ödeme ekle
            selectedUsers.forEach(userId => {
                const newPayment = {
                    id: nextId.payments++,
                    userId: userId,
                    year: type === 'yearly_fee' ? parseInt(year) : new Date().getFullYear(),
                    type: typeText,
                    amount: amount,
                    currency: currency,
                    status: 'Чакаща',
                    date: '',
                    description: description
                };
                
                payments.push(newPayment);
            });
            
            loadBills();
            loadSummary();
            
            // Formu temizle
            document.getElementById('billAmount').value = '';
            document.getElementById('billDescription').value = '';
            
            // Tüm seçimleri kaldır
            const checkboxes = billUserSelection.querySelectorAll('input[type="checkbox"]');
            checkboxes.forEach(checkbox => {
                checkbox.checked = false;
            });
            selectAllUsers.checked = false;
            
            alert(`Успешно добавени ${selectedUsers.length} плащания!`);
        }
        
        // Faturaları yükle
        function loadBills() {
            const tableBody = document.querySelector('#billsTable tbody');
            const paginationContainer = document.getElementById('billsPagination');
            
            const paginatedData = paginateData(payments, currentPage.bills, itemsPerPage);
            
            tableBody.innerHTML = '';
            
            paginatedData.data.forEach(payment => {
                const user = users.find(u => u.id === payment.userId);
                const userName = user ? user.name : 'Неизвестен';
                
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>${userName}</td>
                    <td>${payment.type}</td>
                    <td>${formatCurrency(payment.amount, payment.currency)}</td>
                    <td>${payment.year}</td>
                    <td>${payment.date}</td>
                    <td>${payment.description}</td>
                    <td><span class="status-${payment.status === 'Платена' ? 'paid' : 'pending'}">${payment.status}</span></td>
                    <td>
                        <button class="btn-small btn-secondary" onclick="payBill(${payment.id})">Плати</button>
                        <button class="btn-small btn-danger" onclick="deleteBill(${payment.id})">Изтрий</button>
                    </td>
                `;
                tableBody.appendChild(row);
            });
            
            createPagination(paginatedData.totalPages, currentPage.bills, paginationContainer, 'bills');
        }
        
        // Ödemeyi ödenmiş olarak işaretle
        function payBill(paymentId) {
            const paymentIndex = payments.findIndex(p => p.id === paymentId);
            if (paymentIndex !== -1) {
                payments[paymentIndex].status = 'Платена';
                payments[paymentIndex].date = new Date().toLocaleDateString('bg-BG');
                loadBills();
                loadSummary();
                alert('Плащането е маркирано като платено!');
            }
        }
        
        // Ödemeyi sil
        function deleteBill(paymentId) {
            if (confirm('Сигурни ли сте, че искате да изтриете това плащане?')) {
                payments = payments.filter(payment => payment.id !== paymentId);
                loadBills();
                loadSummary();
            }
        }
        
        // Kullanıcıları yükle
        function loadMembers() {
            const tableBody = document.querySelector('#membersTable tbody');
            const paginationContainer = document.getElementById('membersPagination');
            
            const paginatedData = paginateData(users, currentPage.members, itemsPerPage);
            
            tableBody.innerHTML = '';
            
            paginatedData.data.forEach(user => {
                let roleText = '';
                
                switch(user.role) {
                    case 'chairman': roleText = 'Председател'; break;
                    case 'secretary': roleText = 'Секретар/Касиер'; break;
                    case 'imam': roleText = 'Имам'; break;
                    case 'member': roleText = 'Член на съвета'; break;
                    case 'public': roleText = 'Хора/Общност'; break;
                    default: roleText = 'Член';
                }
                
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>${user.name}</td>
                    <td>${roleText}</td>
                    <td>
                        <button class="btn-small btn-danger" onclick="deleteUser(${user.id})">Изтрий</button>
                    </td>
                `;
                tableBody.appendChild(row);
            });
            
            createPagination(paginatedData.totalPages, currentPage.members, paginationContainer, 'members');
        }
        
        // Kullanıcı sil
        function deleteUser(userId) {
            if (confirm('Сигурни ли сте, че искате да изтриете този потребител?')) {
                users = users.filter(user => user.id !== userId);
                payments = payments.filter(payment => payment.userId !== userId);
                donations = donations.filter(donation => donation.userId !== userId);
                
                loadMembers();
                loadUserSelection();
                loadBillUserSelection();
                loadBills();
                loadSummary();
            }
        }
        
        // Özet bilgileri yükle
        function loadSummary() {
            const totalIncome = payments
                .filter(p => p.status === 'Платена')
                .reduce((sum, payment) => sum + payment.amount, 0) + 
                donations.reduce((sum, donation) => sum + donation.amount, 0);
                
            const totalExpense = bills
                .filter(b => b.status === 'Платена')
                .reduce((sum, bill) => sum + bill.amount, 0);
                
            const netStatus = totalIncome - totalExpense;
            
            document.getElementById('totalIncome').textContent = formatCurrency(totalIncome, 'bgn');
            document.getElementById('totalExpense').textContent = formatCurrency(totalExpense, 'bgn');
            document.getElementById('netStatus').textContent = formatCurrency(netStatus, 'bgn');
        }
        
        // Rapor oluştur
        function generateReport() {
            const period = document.getElementById('reportPeriod').value;
            let reportText = '';
            
            switch(period) {
                case 'monthly':
                    reportText = 'Месечна справка за приходи и разходи е генерирана. За подробна информация можете да използвате функцията за печат.';
                    break;
                case 'quarterly':
                    reportText = 'Тримесечна справка за приходи и разходи е генерирана. За подробна информация можете да използвате функцията за печат.';
                    break;
                case 'yearly':
                    reportText = 'Годишна справка за приходи и разходи е генерирана. За подробна информация можете да използвате функцията за печат.';
                    break;
            }
            
            document.getElementById('reportResult').innerHTML = `
                <div class="alert alert-success">
                    ${reportText}
                </div>
                <button class="print-btn" onclick="window.print()">Отпечатай справка</button>
            `;
        }
        
        // Sistem sıfırlama
        function resetSystem() {
            if (confirm('ВНИМАНИЕ: Това действие ще изтрие всички данни и ще върне системата в първоначално състояние. Това действие е необратимо!')) {
                users = [
                    { id: 1, username: "Encümenlik2", password: "14531", role: "secretary", name: "Encümen Sekreteri" },
                    { id: 2, username: "Ahmet Yılmaz", password: "12345", role: "chairman", name: "Ahmet Yılmaz" },
                    { id: 3, username: "Mehmet Demir", password: "12345", role: "public", name: "Mehmet Demir" },
                    { id: 4, username: "Ayşe Kaya", password: "12345", role: "public", name: "Ayşe Kaya" }
                ];
                
                payments = [];
                donations = [];
                bills = [];
                
                nextId = {
                    users: 5,
                    payments: 1,
                    donations: 1,
                    bills: 1
                };
                
                currentPage = {
                    payments: 1,
                    donations: 1,
                    members: 1,
                    bills: 1
                };
                
                loadPayments();
                loadDonations();
                loadMembers();
                loadBills();
                loadSummary();
                loadUserSelection();
                loadBillUserSelection();
                
                alert('Системата е нулирана успешно!');
            }
        }
        
        // Buton event listener'larını bağla
        addMemberBtn.addEventListener('click', addMemberHandler);
        addBillBtn.addEventListener('click', addBillHandler);
        generateReportBtn.addEventListener('click', generateReport);
        resetSystemBtn.addEventListener('click', resetSystem);
        selectUser.addEventListener('change', loadSelectedUserInfo);
        selectAllUsers.addEventListener('change', toggleSelectAllUsers);
        
        // Para birimi değişim listener'ları
        document.getElementById('paymentCurrency').addEventListener('change', loadPayments);
        document.getElementById('donationCurrency').addEventListener('change', loadDonations);
        
        // Test için konsol çıktısı
        console.log("Mevcut kullanıcılar:", users);
    </script>
</body>
</html>
