<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>会议室预定系统 - 黑金主题</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- 添加Firebase SDK -->
    <script src="https://www.gstatic.com/firebasejs/8.10.0/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.0/firebase-database.js"></script>
    <style>
        /* 保持原有样式不变，添加一些新样式 */
        
        .login-section {
            background: linear-gradient(145deg, #1a1a1a, #0d0d0d);
            border-radius: 12px;
            padding: 30px;
            margin-bottom: 30px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            border: 1px solid #333;
            text-align: center;
        }
        
        .login-input {
            width: 100%;
            max-width: 300px;
            padding: 12px;
            margin: 10px 0;
            background-color: #151515;
            color: #e0c080;
            border: 1px solid #444;
            border-radius: 6px;
            font-size: 1rem;
        }
        
        .login-btn {
            background-color: #d4af37;
            color: #0a0a0a;
            border: none;
            padding: 12px 30px;
            border-radius: 6px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            margin-top: 10px;
        }
        
        .login-btn:hover {
            background-color: #e0c080;
        }
        
        .user-info {
            position: fixed;
            top: 20px;
            right: 20px;
            background: rgba(26, 26, 26, 0.9);
            padding: 10px 20px;
            border-radius: 8px;
            border: 1px solid #d4af37;
            z-index: 1000;
        }
        
        .admin-controls {
            background: linear-gradient(145deg, #1a1a1a, #0d0d0d);
            border-radius: 12px;
            padding: 20px;
            margin-top: 20px;
            border: 1px solid #333;
        }
    </style>
</head>
<body>
    <div class="container" id="app-container">
        <!-- 登录界面 -->
        <div id="login-section" class="login-section">
            <h2 style="color: #d4af37; margin-bottom: 20px;"><i class="fas fa-door-open"></i> 会议室预定系统</h2>
            <p style="color: #b0a070; margin-bottom: 30px;">请输入您的姓名开始使用系统</p>
            <input type="text" id="user-name" class="login-input" placeholder="请输入您的姓名" maxlength="20">
            <div style="margin-top: 20px;">
                <button id="start-btn" class="login-btn">
                    <i class="fas fa-sign-in-alt"></i> 进入系统
                </button>
            </div>
            <div style="margin-top: 30px; color: #888; font-size: 0.9rem;">
                <p>提示：所有数据将实时同步，团队成员可共同使用</p>
            </div>
        </div>
        
        <!-- 主应用界面（初始隐藏） -->
        <div id="main-app" style="display: none;">
            <header>
                <h1><i class="fas fa-calendar-alt"></i> 会议室预定系统</h1>
                <p class="subtitle">黑金主题 • 2026年全年 • 团队共享 • 实时同步</p>
            </header>
            
            <div class="main-content">
                <!-- 左侧日历部分 -->
                <section class="calendar-section">
                    <div class="card">
                        <h2 class="section-title"><i class="far fa-calendar"></i> 会议室日历</h2>
                        
                        <!-- 月份选择器 -->
                        <div class="month-selector">
                            <select id="month-select">
                                <option value="0">一月</option>
                                <option value="1">二月</option>
                                <option value="2" selected>三月</option>
                                <option value="3">四月</option>
                                <option value="4">五月</option>
                                <option value="5">六月</option>
                                <option value="6">七月</option>
                                <option value="7">八月</option>
                                <option value="8">九月</option>
                                <option value="9">十月</option>
                                <option value="10">十一月</option>
                                <option value="11">十二月</option>
                            </select>
                            <span style="color: #e0c080; font-weight: bold; white-space: nowrap;">2026年</span>
                        </div>
                        
                        <!-- 日历 -->
                        <div class="calendar">
                            <div class="calendar-header">
                                <h3><i class="far fa-calendar"></i> <span id="current-month-year">三月 2026</span></h3>
                                <div class="calendar-nav">
                                    <button id="prev-year"><i class="fas fa-angle-double-left"></i></button>
                                    <button id="prev-month"><i class="fas fa-chevron-left"></i></button>
                                    <button id="today">今天</button>
                                    <button id="next-month"><i class="fas fa-chevron-right"></i></button>
                                    <button id="next-year"><i class="fas fa-angle-double-right"></i></button>
                                </div>
                            </div>
                            <div class="weekdays">
                                <div class="weekday">日</div>
                                <div class="weekday">一</div>
                                <div class="weekday">二</div>
                                <div class="weekday">三</div>
                                <div class="weekday">四</div>
                                <div class="weekday">五</div>
                                <div class="weekday">六</div>
                            </div>
                            <div class="days" id="calendar-days">
                                <!-- 日历日期将通过JavaScript动态生成 -->
                            </div>
                        </div>
                        
                        <div class="bookings-display">
                            <h3 class="section-title"><i class="fas fa-list-check"></i> 当日预约</h3>
                            <div class="bookings-list" id="today-bookings">
                                <!-- 当日预约将通过JavaScript动态生成 -->
                            </div>
                        </div>
                    </div>
                </section>
                
                <!-- 右侧预约部分 -->
                <section class="booking-section">
                    <div class="card">
                        <h2 class="section-title"><i class="fas fa-clock"></i> 会议室预定</h2>
                        
                        <!-- 用户信息显示 -->
                        <div id="user-info-display" style="background-color: #151515; padding: 10px 15px; border-radius: 6px; margin-bottom: 20px; border: 1px solid #444;">
                            <div style="display: flex; justify-content: space-between; align-items: center;">
                                <div>
                                    <span style="color: #d4af37;"><i class="fas fa-user"></i> 当前用户：</span>
                                    <span id="current-user-name" style="color: #e0c080; font-weight: bold;"></span>
                                </div>
                                <button id="logout-btn" class="btn-small" style="background-color: #333; color: #e0c080; border: none; padding: 5px 10px; border-radius: 4px; cursor: pointer;">
                                    <i class="fas fa-sign-out-alt"></i> 退出
                                </button>
                            </div>
                        </div>
                        
                        <!-- 会议室选择 -->
                        <div class="rooms-section">
                            <h3 class="period-title"><i class="fas fa-door-closed"></i> 选择会议室</h3>
                            <div class="rooms" id="rooms-container">
                                <!-- 会议室将通过JavaScript动态生成 -->
                            </div>
                        </div>
                        
                        <!-- 时间段选择 -->
                        <div class="time-slots">
                            <div class="time-period">
                                <h3 class="period-title"><i class="fas fa-sun"></i> 上午时段 (9:00-12:00)</h3>
                                <div class="slots-grid" id="morning-slots">
                                    <!-- 上午时间段将通过JavaScript动态生成 -->
                                </div>
                            </div>
                            
                            <div class="time-period">
                                <h3 class="period-title"><i class="fas fa-moon"></i> 下午时段 (12:00-19:00)</h3>
                                <div class="slots-grid" id="afternoon-slots">
                                    <!-- 下午时间段将通过JavaScript动态生成 -->
                                </div>
                            </div>
                        </div>
                        
                        <!-- 团队选择 -->
                        <div class="team-select">
                            <h3 class="period-title"><i class="fas fa-users"></i> 选择团队小组</h3>
                            <select id="team-select">
                                <option value="">请选择团队小组</option>
                                <!-- 团队选项将通过JavaScript动态生成 -->
                            </select>
                        </div>
                        
                        <!-- 操作按钮 -->
                        <div class="actions">
                            <button class="btn btn-secondary" id="reset-btn">
                                <i class="fas fa-undo"></i> 重置选择
                            </button>
                            <button class="btn btn-primary" id="book-btn">
                                <i class="fas fa-bookmark"></i> 预约会议室
                            </button>
                            <button class="btn btn-secondary" id="edit-btn">
                                <i class="fas fa-edit"></i> 修改预约
                            </button>
                        </div>
                        
                        <!-- 所有预约显示 -->
                        <div class="bookings-display">
                            <h3 class="section-title"><i class="fas fa-calendar-check"></i> 所有预约</h3>
                            <div class="bookings-list" id="all-bookings">
                                <!-- 所有预约将通过JavaScript动态生成 -->
                            </div>
                        </div>
                        
                        <!-- 管理员控制面板 -->
                        <div class="admin-controls" id="admin-controls" style="display: none;">
                            <h3 class="period-title"><i class="fas fa-cog"></i> 管理员控制</h3>
                            <div style="display: flex; gap: 10px; margin-top: 15px;">
                                <button id="export-btn" class="btn-small">
                                    <i class="fas fa-download"></i> 导出数据
                                </button>
                                <button id="clear-btn" class="btn-small" style="background-color: #8b0000;">
                                    <i class="fas fa-trash"></i> 清空所有预约
                                </button>
                            </div>
                        </div>
                    </div>
                </section>
            </div>
        </div>
    </div>

    <script>
        // ==================== Firebase配置 ====================
        // 注意：您需要替换为您自己的Firebase配置
        const firebaseConfig = {
            apiKey: "AIzaSyCwYQ6Zz7X4FpX8KjLk8mN9oPqR0sT1u2V3",
            authDomain: "meeting-room-booking-2026.firebaseapp.com",
            databaseURL: "https://meeting-room-booking-2026-default-rtdb.firebaseio.com",
            projectId: "meeting-room-booking-2026",
            storageBucket: "meeting-room-booking-2026.appspot.com",
            messagingSenderId: "123456789012",
            appId: "1:123456789012:web:abcdef1234567890abcdef"
        };
        
        // ==================== 应用配置 ====================
        const ADMIN_USERS = ["admin", "管理员", "行政部"]; // 管理员用户列表
        
        // ==================== 应用状态 ====================
        let currentUser = null;
        let bookings = [];
        let realtimeListener = null;
        
        // 当前选择的状态
        let currentState = {
            selectedDate: null,
            selectedDateStr: null,
            selectedRoom: null,
            selectedTimeSlots: [],
            selectedTeam: null,
            editingBookingId: null
        };
        
        // 日历状态
        let calendarState = {
            currentYear: 2026,
            currentMonth: 2, // 0-11, 2表示3月
            today: new Date()
        };
        
        // ==================== 初始化函数 ====================
        async function init() {
            // 检查本地存储中是否有用户信息
            const savedUser = localStorage.getItem('meetingRoomUser');
            if (savedUser) {
                try {
                    currentUser = JSON.parse(savedUser);
                    showMainApp();
                    initFirebase();
                } catch (e) {
                    showLogin();
                }
            } else {
                showLogin();
            }
            
            setupEventListeners();
        }
        
        // ==================== Firebase初始化 ====================
        function initFirebase() {
            try {
                // 初始化Firebase
                if (!firebase.apps.length) {
                    firebase.initializeApp(firebaseConfig);
                }
                
                // 设置实时监听
                setupRealtimeListener();
                
                // 显示用户信息
                document.getElementById('current-user-name').textContent = currentUser.name;
                
                // 检查是否是管理员
                if (ADMIN_USERS.includes(currentUser.name)) {
                    document.getElementById('admin-controls').style.display = 'block';
                }
            } catch (error) {
                console.error("Firebase初始化失败:", error);
                alert("无法连接到数据服务器，请检查网络连接");
                // 使用本地存储作为后备
                loadFromLocalStorage();
            }
        }
        
        // ==================== 实时数据监听 ====================
        function setupRealtimeListener() {
            const database = firebase.database();
            const bookingsRef = database.ref('bookings');
            
            // 移除之前的监听器
            if (realtimeListener) {
                bookingsRef.off('value', realtimeListener);
            }
            
            // 设置新的监听器
            realtimeListener = bookingsRef.on('value', (snapshot) => {
                const data = snapshot.val();
                if (data) {
                    // 转换Firebase对象为数组
                    bookings = Object.values(data);
                    // 为每个预约添加id
                    bookings.forEach((booking, index) => {
                        booking.id = Object.keys(data)[index];
                    });
                    
                    // 更新UI
                    renderAllBookings();
                    updateTodayBookings();
                    renderCalendar();
                    
                    // 同时保存到本地存储作为备份
                    localStorage.setItem('meetingRoomBookingsBackup', JSON.stringify(bookings));
                } else {
                    bookings = [];
                    renderAllBookings();
                    updateTodayBookings();
                    renderCalendar();
                }
            }, (error) => {
                console.error("数据同步错误:", error);
                // 如果Firebase失败，尝试从本地存储加载
                loadFromLocalStorage();
            });
        }
        
        // ==================== 本地存储后备 ====================
        function loadFromLocalStorage() {
            const backup = localStorage.getItem('meetingRoomBookingsBackup');
            if (backup) {
                try {
                    bookings = JSON.parse(backup);
                    renderAllBookings();
                    updateTodayBookings();
                    renderCalendar();
                } catch (e) {
                    console.error("本地存储数据加载失败:", e);
                }
            }
        }
        
        // ==================== 用户界面控制 ====================
        function showLogin() {
            document.getElementById('login-section').style.display = 'block';
            document.getElementById('main-app').style.display = 'none';
        }
        
        function showMainApp() {
            document.getElementById('login-section').style.display = 'none';
            document.getElementById('main-app').style.display = 'block';
            
            // 初始化应用
            renderCalendar();
            renderRooms();
            renderTimeSlots();
            renderTeamSelect();
        }
        
        // ==================== 用户管理 ====================
        function loginUser() {
            const userName = document.getElementById('user-name').value.trim();
            if (!userName) {
                alert('请输入您的姓名');
                return;
            }
            
            // 创建用户对象
            currentUser = {
                name: userName,
                loginTime: new Date().toISOString(),
                id: Date.now().toString() + Math.random().toString(36).substr(2, 9)
            };
            
            // 保存到本地存储
            localStorage.setItem('meetingRoomUser', JSON.stringify(currentUser));
            
            // 显示主应用
            showMainApp();
            initFirebase();
        }
        
        function logoutUser() {
            if (confirm('确定要退出登录吗？')) {
                // 移除实时监听
                if (realtimeListener && firebase.apps.length) {
                    const database = firebase.database();
                    const bookingsRef = database.ref('bookings');
                    bookingsRef.off('value', realtimeListener);
                }
                
                // 清除用户信息
                currentUser = null;
                localStorage.removeItem('meetingRoomUser');
                
                // 显示登录界面
                showLogin();
            }
        }
        
        // ==================== 数据操作函数 ====================
        async function saveBooking(booking) {
            try {
                const database = firebase.database();
                const bookingsRef = database.ref('bookings');
                
                if (currentState.editingBookingId) {
                    // 更新现有预约
                    await bookingsRef.child(currentState.editingBookingId).update(booking);
                    currentState.editingBookingId = null;
                    document.getElementById('edit-btn').innerHTML = '<i class="fas fa-edit"></i> 修改预约';
                } else {
                    // 添加新预约
                    await bookingsRef.push(booking);
                }
                
                // 显示成功消息
                alert(currentState.editingBookingId ? '预约修改成功！' : '预约成功！');
                
                // 重置选择
                resetSelection();
                
                return true;
            } catch (error) {
                console.error("保存预约失败:", error);
                alert("保存失败，请稍后重试");
                return false;
            }
        }
        
        async function deleteBooking(bookingId) {
            if (!confirm('确定要删除此预约吗？')) return;
            
            try {
                const database = firebase.database();
                const bookingRef = database.ref('bookings').child(bookingId);
                await bookingRef.remove();
                
                // 从本地数组中也删除
                bookings = bookings.filter(b => b.id !== bookingId);
                
                alert('预约已删除');
            } catch (error) {
                console.error("删除预约失败:", error);
                alert("删除失败，请稍后重试");
            }
        }
        
        async function clearAllBookings() {
            if (!confirm('警告：这将删除所有预约数据，确定要继续吗？')) return;
            
            try {
                const database = firebase.database();
                const bookingsRef = database.ref('bookings');
                await bookingsRef.remove();
                
                bookings = [];
                alert('所有预约已清空');
            } catch (error) {
                console.error("清空数据失败:", error);
                alert("清空失败，请稍后重试");
            }
        }
        
        function exportData() {
            const dataStr = JSON.stringify(bookings, null, 2);
            const dataUri = 'data:application/json;charset=utf-8,'+ encodeURIComponent(dataStr);
            
            const exportFileDefaultName = `会议室预约数据_${new Date().toISOString().split('T')[0]}.json`;
            
            const linkElement = document.createElement('a');
            linkElement.setAttribute('href', dataUri);
            linkElement.setAttribute('download', exportFileDefaultName);
            linkElement.click();
        }
        
        // ==================== 原有的渲染函数（保持不变） ====================
        // 注意：这里只列出了函数签名，具体实现与之前相同
        function renderCalendar() { /* 实现与之前相同 */ }
        function selectDate(day, dateStr = null) { /* 实现与之前相同 */ }
        function changeMonth(delta) { /* 实现与之前相同 */ }
        function changeYear(delta) { /* 实现与之前相同 */ }
        function goToToday() { /* 实现与之前相同 */ }
        function renderRooms() { /* 实现与之前相同 */ }
        function selectRoom(roomId) { /* 实现与之前相同 */ }
        function renderTimeSlots() { /* 实现与之前相同 */ }
        function toggleTimeSlot(time) { /* 实现与之前相同 */ }
        function timeToMinutes(timeStr) { /* 实现与之前相同 */ }
        function minutesToTime(minutes) { /* 实现与之前相同 */ }
        function getTimeDisplayFormat(selectedSlots) { /* 实现与之前相同 */ }
        function renderTeamSelect() { /* 实现与之前相同 */ }
        function renderAllBookings() { /* 实现与之前相同 */ }
        function updateTodayBookings() { /* 实现与之前相同 */ }
        function resetSelection() { /* 实现与之前相同 */ }
        function editBooking(bookingId) { /* 实现与之前相同，但需要调用saveBooking */ }
        
        // ==================== 预约会议室函数 ====================
        async function bookRoom() {
            // 验证用户登录
            if (!currentUser) {
                alert('请先登录');
                showLogin();
                return;
            }
            
            // 验证输入（与之前相同）
            if (!currentState.selectedDateStr) {
                alert('请选择日期');
                return;
            }
            
            if (!currentState.selectedRoom) {
                alert('请选择会议室');
                return;
            }
            
            if (currentState.selectedTimeSlots.length === 0) {
                alert('请选择时间段');
                return;
            }
            
            if (!currentState.selectedTeam) {
                alert('请选择团队小组');
                return;
            }
            
            // 检查会议室在该时间段是否已被预约
            const roomName = rooms.find(r => r.id === currentState.selectedRoom).name;
            const hasConflict = bookings.some(booking => {
                // 如果是修改自己的预约，跳过检查
                if (currentState.editingBookingId && booking.id === currentState.editingBookingId) {
                    return false;
                }
                
                // 检查同一天、同一会议室
                if (booking.date === currentState.selectedDateStr && booking.room === roomName) {
                    // 检查时间段是否有重叠
                    return booking.timeSlots.some(slot => currentState.selectedTimeSlots.includes(slot));
                }
                return false;
            });
            
            if (hasConflict) {
                alert('该会议室在所选时间段已被预约，请选择其他时间或会议室');
                return;
            }
            
            // 创建预约对象
            const booking = {
                date: currentState.selectedDateStr,
                room: roomName,
                team: currentState.selectedTeam,
                timeSlots: [...currentState.selectedTimeSlots],
                displayTime: getTimeDisplayFormat(currentState.selectedTimeSlots),
                bookedBy: currentUser.name,
                bookedAt: new Date().toISOString(),
                updatedAt: new Date().toISOString()
            };
            
            // 保存到数据库
            const success = await saveBooking(booking);
            
            if (success) {
                // 重置选择
                resetSelection();
            }
        }
        
        // ==================== 事件监听器设置 ====================
        function setupEventListeners() {
            // 登录相关
            document.getElementById('start-btn').addEventListener('click', loginUser);
            document.getElementById('user-name').addEventListener('keypress', (e) => {
                if (e.key === 'Enter') loginUser();
            });
            document.getElementById('logout-btn').addEventListener('click', logoutUser);
            
            // 预约相关
            document.getElementById('book-btn').addEventListener('click', bookRoom);
            document.getElementById('reset-btn').addEventListener('click', resetSelection);
            
            // 修改按钮
            document.getElementById('edit-btn').addEventListener('click', () => {
                if (currentState.editingBookingId) {
                    // 取消修改
                    resetSelection();
                } else {
                    // 如果没有选择任何预约，提示用户选择一个预约进行修改
                    if (!currentState.selectedDateStr || !currentState.selectedRoom || 
                        currentState.selectedTimeSlots.length === 0 || !currentState.selectedTeam) {
                        alert('请先选择要修改的预约，或填写新的预约信息');
                        return;
                    }
                    
                    // 查找是否有匹配的预约
                    const roomName = rooms.find(r => r.id === currentState.selectedRoom).name;
                    const existingBooking = bookings.find(booking => 
                        booking.date === currentState.selectedDateStr && 
                        booking.room === roomName && 
                        booking.team === currentState.selectedTeam &&
                        JSON.stringify(booking.timeSlots.sort()) === JSON.stringify(currentState.selectedTimeSlots.sort())
                    );
                    
                    if (existingBooking) {
                        editBooking(existingBooking.id);
                    } else {
                        alert('没有找到匹配的预约，请先选择要修改的预约');
                    }
                }
            });
            
            // 日历导航按钮
            document.getElementById('prev-year').addEventListener('click', () => changeYear(-1));
            document.getElementById('prev-month').addEventListener('click', () => changeMonth(-1));
            document.getElementById('today').addEventListener('click', goToToday);
            document.getElementById('next-month').addEventListener('click', () => changeMonth(1));
            document.getElementById('next-year').addEventListener('click', () => changeYear(1));
            
            // 月份选择器
            document.getElementById('month-select').addEventListener('change', (e) => {
                calendarState.currentMonth = parseInt(e.target.value);
                renderCalendar();
                currentState.selectedDate = null;
                currentState.selectedDateStr = null;
                updateTodayBookings();
            });
            
            // 管理员功能
            document.getElementById('export-btn').addEventListener('click', exportData);
            document.getElementById('clear-btn').addEventListener('click', clearAllBookings);
        }
        
        // ==================== 页面加载初始化 ====================
        document.addEventListener('DOMContentLoaded', init);
        
        // ==================== 原有的数据定义 ====================
        const rooms = [
            { id: 1, name: "客户至上会议室" },
            { id: 2, name: "简单会议室" },
            { id: 3, name: "拼搏会议室" },
            { id: 4, name: "分享会议室" }
        ];
        
        const teams = [
            "张大明小组", "余芬小组", "陈沛杉小组", "吴茳丽小组", 
            "王莹莹小组", "陈佩小组", "姜沅汐小组", "直辖杨馥嘉组", 
            "曾琴小组", "直辖杨景晟组", "刘莹小组", "万静小组", 
            "詹文婷小组", "韩沁格小组", "许琛小组", "直辖张琪组", 
            "魏欣欣小组", "卢迪小组", "周琴小组", "直辖同心妍组", 
            "徐璐小组", "邵萍小组", "谈晶小组", "秦怡小组", 
            "李贞小组", "彭莉莉小组", "魏媺霖小组", "市场部", 
            "培训部", "其他内勤科室"
        ];
        
        const timeSlots = [
            "9:00", "9:30", "10:00", "10:30", "11:00", "11:30",
            "12:00", "12:30", "13:00", "13:30", "14:00", "14:30", 
            "15:00", "15:30", "16:00", "16:30", "17:00", "17:30",
            "18:00", "18:30"
        ];
    </script>
</body>
</html>
