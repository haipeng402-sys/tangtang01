<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#e8d5d1">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>👶</text></svg>">
    <title>成长日记</title>
    <style>
        /* ================= 莫兰迪粉调 & 全局变量 ================= */
        :root {
            --primary: #d6c4c2;       /* 主色调：莫兰迪粉灰 */
            --primary-light: #f4ebe8; /* 浅背景：高光粉 */
            --bg-color: #faf7f6;      /* 整体底色 */
            --card-bg: #ffffff;       /* 卡片底色 */
            --text-main: #5c4d4a;     /* 主文本色（低饱和棕） */
            --text-muted: #9e8e8c;    /* 次文本色 */
            --border-radius: 16px;    /* 圆角 */
            --nav-width: 64px;        /* 左侧固定栏宽度 */
            --top-height: 56px;       /* 顶部固定栏高度 */
        }

        * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
        body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; background-color: var(--bg-color); color: var(--text-main); display: flex; height: 100vh; overflow: hidden; }

        /* ================= 布局：左侧固定 64px ================= */
        nav { width: var(--nav-width); background: var(--card-bg); border-right: 1px solid var(--primary-light); display: flex; flex-direction: column; align-items: center; padding-top: calc(var(--top-height) + 10px); z-index: 10; overflow-y: auto; }
        .nav-item { width: 44px; height: 44px; min-height: 44px; margin-bottom: 12px; border-radius: 12px; display: flex; justify-content: center; align-items: center; font-size: 20px; cursor: pointer; transition: all 0.3s; color: var(--text-muted); }
        .nav-item.active { background-color: var(--primary); color: white; box-shadow: 0 4px 8px rgba(214, 196, 194, 0.4); }

        /* ================= 布局：右侧主体 & 顶部 ================= */
        .main-container { flex: 1; display: flex; flex-direction: column; position: relative; }
        header { height: var(--top-height); background: var(--card-bg); display: flex; justify-content: space-between; align-items: center; padding: 0 20px; position: absolute; top: 0; left: 0; right: 0; z-index: 9; box-shadow: 0 2px 10px rgba(0,0,0,0.02); }
        header h1 { font-size: 18px; font-weight: 600; color: var(--text-main); }
        .settings-btn { font-size: 22px; cursor: pointer; color: var(--text-muted); }

        /* 内容区 */
        #content-area { margin-top: var(--top-height); flex: 1; overflow-y: auto; padding: 16px; padding-bottom: 40px; }
        .page { display: none; animation: fadeIn 0.3s ease; }
        .page.active { display: block; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; transform: translateY(0); } }

        /* ================= 圆角卡片 & 折叠组件 ================= */
        .card { background: var(--card-bg); border-radius: var(--border-radius); padding: 16px; margin-bottom: 16px; box-shadow: 0 4px 12px rgba(92, 77, 74, 0.04); }
        .card h3 { font-size: 16px; margin-bottom: 12px; display: flex; align-items: center; gap: 8px; color: var(--text-main); border-bottom: 1px solid var(--primary-light); padding-bottom: 8px; }
        
        details { background: var(--card-bg); border-radius: var(--border-radius); margin-bottom: 12px; box-shadow: 0 2px 8px rgba(92, 77, 74, 0.03); overflow: hidden; }
        summary { padding: 16px; font-weight: 600; cursor: pointer; list-style: none; display: flex; justify-content: space-between; background: var(--primary-light); color: var(--text-main); }
        summary::after { content: '▼'; font-size: 12px; color: var(--text-muted); transition: 0.3s; }
        details[open] summary::after { transform: rotate(180deg); }
        .details-content { padding: 16px; }

        /* 表单与按钮 */
        input[type="text"], input[type="number"], input[type="time"], input[type="date"], select, textarea { width: 100%; padding: 10px; margin-bottom: 12px; border: 1px solid #eee; border-radius: 8px; background: #fafafa; color: var(--text-main); font-size: 14px; outline: none; font-family: inherit; }
        input:focus, select:focus, textarea:focus { border-color: var(--primary); }
        button { background: var(--primary); color: #fff; border: none; padding: 12px 20px; border-radius: 8px; font-size: 14px; cursor: pointer; font-weight: 500; width: 100%; margin-bottom: 8px; }
        button.outline { background: transparent; border: 1px solid var(--primary); color: var(--primary); }
        button.small { padding: 6px 12px; width: auto; font-size: 12px; margin-bottom: 0;}
        button.danger { background: #e7a5a5; }

        /* 模态框 */
        .modal { display: none; position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.4); z-index: 100; justify-content: center; align-items: center; padding: 20px; }
        .modal-content { background: var(--card-bg); width: 100%; max-width: 400px; border-radius: var(--border-radius); padding: 20px; max-height: 90vh; overflow-y: auto; }
        
        /* 列表项 */
        .log-item { display: flex; justify-content: space-between; align-items: center; padding: 10px 0; border-bottom: 1px dashed #eee; font-size: 14px; gap: 8px;}
        .log-item:last-child { border-bottom: none; }
        .del-btn { color: #e7a5a5; font-size: 18px; cursor: pointer; font-weight: bold; }

        /* Checkbox样式 */
        .check-item { display: flex; align-items: center; padding: 12px 0; border-bottom: 1px dashed #eee; }
        .check-item input[type="checkbox"] { width: 20px; height: 20px; margin: 0 10px 0 0; accent-color: var(--primary); }
        
        /* 相册网格 */
        .photo-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(100px, 1fr)); gap: 10px; margin-top: 10px; }
        .photo-card { border-radius: 8px; overflow: hidden; position: relative; border: 1px solid #eee; }
        .photo-card img { width: 100%; height: 100px; object-fit: cover; display: block; }
        .photo-card p { font-size: 12px; padding: 4px; background: rgba(255,255,255,0.8); position: absolute; bottom: 0; width: 100%; text-align: center; margin: 0;}
        .photo-del { position: absolute; top: 4px; right: 4px; background: rgba(0,0,0,0.5); color: white; border-radius: 50%; width: 20px; height: 20px; display: flex; justify-content: center; align-items: center; font-size: 12px; cursor: pointer;}
        
        /* 图表容器 */
        .chart-container { width: 100%; height: 250px; position: relative; margin-top: 10px; background: #fafafa; border-radius: 8px; border: 1px solid #eee; }
        canvas { width: 100%; height: 100%; display: block; }
        
        /* 辅助工具栏 */
        .flex-row { display: flex; gap: 10px; align-items: center; }
        .flex-row input, .flex-row select, .flex-row button { margin-bottom: 0; }
    </style>
</head>
<body>

    <!-- 侧边栏 (9页) -->
    <nav id="sidebar">
        <div class="nav-item active" data-target="page-dashboard" title="仪表盘">🏠</div>
        <div class="nav-item" data-target="page-feeding" title="奶量记录">🍼</div>
        <div class="nav-item" data-target="page-diaper" title="臭臭记录">💩</div>
        <div class="nav-item" data-target="page-care" title="护理&补剂">🧴</div>
        <div class="nav-item" data-target="page-edu" title="早教记录">🧩</div>
        <div class="nav-item" data-target="page-health" title="健康管理">🏥</div>
        <div class="nav-item" data-target="page-todo" title="待办清单">📝</div>
        <div class="nav-item" data-target="page-growth" title="生长曲线">📈</div>
        <div class="nav-item" data-target="page-album" title="备注相册">📷</div>
    </nav>

    <!-- 主体区域 -->
    <div class="main-container">
        <header>
            <h1 id="app-title">成长日记</h1>
            <div class="settings-btn" onclick="openSettings()">⚙️</div>
        </header>

        <div id="content-area">
            
            <!-- 1. 首页仪表盘 -->
            <div id="page-dashboard" class="page active">
                <div class="card">
                    <h3>👶 宝宝档案</h3>
                    <p style="font-size: 24px; font-weight: bold; margin-bottom: 4px;" id="dash-name">加载中...</p>
                    <p style="color: var(--text-muted); font-size: 14px;" id="dash-age">正在计算月龄...</p>
                </div>
                <div class="card">
                    <h3>📊 今日汇总 (<span id="dash-today"></span>)</h3>
                    <div style="display: flex; justify-content: space-around; text-align: center; margin-top: 15px; flex-wrap: wrap; gap: 10px;">
                        <div style="min-width: 30%;">
                            <div style="font-size: 20px; font-weight: bold; color: var(--primary);" id="dash-sum-ml">0 ml</div>
                            <div style="font-size: 12px; color: var(--text-muted);">今日奶量</div>
                        </div>
                        <div style="min-width: 30%;">
                            <div style="font-size: 20px; font-weight: bold; color: var(--primary);" id="dash-sum-feed">0 次</div>
                            <div style="font-size: 12px; color: var(--text-muted);">喂养次数</div>
                        </div>
                        <div style="min-width: 30%;">
                            <div style="font-size: 20px; font-weight: bold; color: var(--primary);" id="dash-sum-diaper">0 次</div>
                            <div style="font-size: 12px; color: var(--text-muted);">今日换尿布</div>
                        </div>
                        <div style="min-width: 45%; margin-top: 10px; background: #fafafa; padding: 10px; border-radius: 8px;">
                            <div style="font-size: 14px; font-weight: bold; color: var(--text-main);" id="dash-sum-d3">未打卡</div>
                            <div style="font-size: 12px; color: var(--text-muted);">D3/AD补剂</div>
                        </div>
                        <div style="min-width: 45%; margin-top: 10px; background: #fafafa; padding: 10px; border-radius: 8px;">
                            <div style="font-size: 14px; font-weight: bold; color: var(--text-main);" id="dash-sum-care">未完成</div>
                            <div style="font-size: 12px; color: var(--text-muted);">日常护理</div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- 2. 奶量记录 & 搭配方案 -->
            <div id="page-feeding" class="page">
                <div class="card">
                    <h3>➕ 新增喂养记录</h3>
                    <div class="flex-row">
                        <input type="time" id="feed-time" required>
                        <select id="feed-type">
                            <option value="母乳">母乳</option>
                            <option value="配方奶">配方奶</option>
                            <option value="辅食">辅食</option>
                        </select>
                    </div>
                    <input type="number" id="feed-ml" placeholder="单次奶量/食量 (ml/g)" required>
                    <button onclick="addFeeding()">记录一下</button>
                    <button class="outline" onclick="document.getElementById('plan-modal').style.display='flex'">📖 0-6月龄搭配方案查询</button>
                </div>
                <div id="feeding-history"></div>
            </div>

            <!-- 3. 臭臭记录 -->
            <div id="page-diaper" class="page">
                <div class="card">
                    <h3>💩 臭臭/换尿布记录</h3>
                    <input type="time" id="diaper-time" required>
                    <div class="flex-row">
                        <select id="diaper-type">
                            <option value="嘘嘘">嘘嘘 (小便)</option>
                            <option value="便便">便便 (大便)</option>
                            <option value="混合">混合</option>
                        </select>
                        <select id="diaper-color">
                            <option value="正常(金黄/绿)">正常 (金黄/绿)</option>
                            <option value="异常(红/白/黑)">异常 (红/白/黑)</option>
                        </select>
                    </div>
                    <select id="diaper-status">
                        <option value="糊状/软便">糊状/软便</option>
                        <option value="水样/稀便">水样/稀便 (警惕腹泻)</option>
                        <option value="干硬/颗粒">干硬/颗粒 (警惕便秘)</option>
                    </select>
                    <input type="text" id="diaper-note" placeholder="备注 (异常情况等)">
                    <button onclick="addDiaper()">保存记录</button>
                </div>
                <div id="diaper-history"></div>
            </div>

            <!-- 4. 护理与补剂打卡 -->
            <div id="page-care" class="page">
                <div class="card">
                    <h3>🧴 今日护理 & 补剂打卡</h3>
                    <p style="font-size: 12px; color: var(--text-muted); margin-bottom: 12px;">日期: <span id="care-date"></span> (自动保存)</p>
                    <div class="check-item"><input type="checkbox" id="care-d3" onchange="saveCare()"><label for="care-d3">维生素 D3 滴剂</label></div>
                    <div class="check-item"><input type="checkbox" id="care-ad" onchange="saveCare()"><label for="care-ad">维生素 AD 滴剂</label></div>
                    <div class="check-item"><input type="checkbox" id="care-face" onchange="saveCare()"><label for="care-face">早晚洗脸/口腔清洁</label></div>
                    <div class="check-item"><input type="checkbox" id="care-bath" onchange="saveCare()"><label for="care-bath">洗澡去汗</label></div>
                    <div class="check-item" style="border:none;"><input type="checkbox" id="care-hair" onchange="saveCare()"><label for="care-hair">洗头/抚触按摩</label></div>
                </div>
            </div>

            <!-- 5. 早教记录 -->
            <div id="page-edu" class="page">
                <div class="card">
                    <h3>🧩 发育里程碑 & 早教</h3>
                    <input type="date" id="edu-date">
                    <input type="text" id="edu-title" placeholder="例如: 第一次翻身、练习抬头">
                    <textarea id="edu-note" placeholder="详细表现或早教活动记录 (如: 追视黑白卡5分钟)..." rows="3"></textarea>
                    <button onclick="addEdu()">添加早教记录</button>
                </div>
                <div id="edu-history"></div>
            </div>

            <!-- 6. 健康管理 -->
            <div id="page-health" class="page">
                
                <div class="card">
                    <h3>🌡️ 体温记录</h3>
                    <div class="flex-row">
                        <input type="date" id="temp-date" required>
                        <input type="time" id="temp-time" required>
                    </div>
                    <input type="number" id="temp-val" placeholder="体温 (℃) - 例如 36.5" step="0.1" required>
                    <button onclick="addTemperature()">保存体温</button>
                </div>
                <div id="temp-history"></div>

                <div class="card">
                    <h3>🏥 疫苗接种与健康状态</h3>
                    <details style="margin-bottom: 16px;">
                        <summary>基础疫苗清单 (可勾选)</summary>
                        <div class="details-content" id="vaccine-list">
                            <!-- 动态渲染 -->
                        </div>
                    </details>
                    
                    <h4 style="font-size: 14px; margin-bottom: 10px; color: var(--text-main);">➕ 异常状态/就医记录</h4>
                    <input type="date" id="health-date">
                    <input type="text" id="health-symptom" placeholder="症状 (如: 发烧38.5度、咳嗽)">
                    <textarea id="health-note" placeholder="用药记录及医生嘱咐..." rows="2"></textarea>
                    <button onclick="addHealth()">保存健康记录</button>
                </div>
                <div id="health-history"></div>
            </div>

            <!-- 7. 待办清单 -->
            <div id="page-todo" class="page">
                <div class="card">
                    <h3>📝 待办与购物清单</h3>
                    <div class="flex-row">
                        <input type="text" id="todo-input" placeholder="输入待办事项或需购物品..." style="margin-bottom:0;">
                        <button class="small" onclick="addTodo()" style="padding: 10px 15px;">添加</button>
                    </div>
                </div>
                <div class="card" id="todo-list" style="padding: 8px 16px;">
                    <!-- 动态渲染 -->
                </div>
            </div>

            <!-- 8. 生长曲线 -->
            <div id="page-growth" class="page">
                <div class="card">
                    <h3>📈 身高体重记录</h3>
                    <div class="flex-row">
                        <input type="date" id="growth-date" required>
                    </div>
                    <div class="flex-row">
                        <input type="number" id="growth-height" placeholder="身高 (cm)" step="0.1">
                        <input type="number" id="growth-weight" placeholder="体重 (kg)" step="0.1">
                    </div>
                    <button onclick="addGrowth()">保存测量数据</button>
                </div>
                <div class="card">
                    <h3>生长趋势图</h3>
                    <div style="font-size:10px; color:#999; text-align:center;">红线:体重(kg) / 蓝线:身高(cm)</div>
                    <div class="chart-container">
                        <canvas id="growthCanvas"></canvas>
                    </div>
                </div>
                <div id="growth-history"></div>
            </div>

            <!-- 9. 备注与相册 -->
            <div id="page-album" class="page">
                <div class="card">
                    <h3>📷 日常快照 (本地压缩)</h3>
                    <p style="font-size: 12px; color: var(--text-muted); margin-bottom: 10px;">注：照片将压缩为缩略图后保存在本地，防止存储空间爆满。</p>
                    <input type="date" id="album-date">
                    <input type="text" id="album-note" placeholder="照片描述 (选填)">
                    <input type="file" id="album-file" accept="image/*" style="display: none;" onchange="handleImageUpload(event)">
                    <button onclick="document.getElementById('album-file').click()">选择照片并保存</button>
                </div>
                <div id="album-history"></div>
            </div>

        </div>
    </div>

    <!-- 设置弹窗 -->
    <div id="settings-modal" class="modal">
        <div class="modal-content">
            <h3 style="margin-bottom: 16px;">设置与数据同步</h3>
            <label style="font-size: 12px; color: var(--text-muted);">宝宝姓名/昵称</label>
            <input type="text" id="setting-name" placeholder="例如: 海宝宝">
            <label style="font-size: 12px; color: var(--text-muted);">出生日期</label>
            <input type="date" id="setting-birth">
            
            <button onclick="saveSettings()" style="margin-top: 10px;">保存设置</button>
            <hr style="border: 0; border-top: 1px dashed #eee; margin: 16px 0;">
            <p style="font-size: 12px; color: var(--text-muted); margin-bottom: 8px;">数据导入/导出 (用于跨设备联网共享数据)</p>
            <button class="outline" onclick="exportData()">📤 导出备份 (JSON)</button>
            <input type="file" id="import-file" style="display: none;" accept=".json" onchange="importData(event)">
            <button class="outline" onclick="document.getElementById('import-file').click()">📥 导入备份</button>
            <button class="outline danger" onclick="clearAllData()" style="margin-top: 20px;">⚠️ 清空所有数据</button>
            <button class="outline" onclick="closeSettings()" style="border-color: #ccc; color: #666; margin-top: 8px;">关闭</button>
        </div>
    </div>

    <!-- 搭配方案弹窗 -->
    <div id="plan-modal" class="modal">
        <div class="modal-content">
            <h3 style="margin-bottom: 12px;">🍼 0-6月龄搭配建议</h3>
            <input type="text" id="plan-search" placeholder="搜索关键词 (如: 肠绞痛, 辅食)" onkeyup="filterPlans()">
            <div id="plan-list" style="max-height: 50vh; overflow-y: auto; font-size: 14px; margin-top: 10px; color: var(--text-main);">
                <div class="plan-item" style="margin-bottom: 10px; padding-bottom: 10px; border-bottom: 1px solid #eee;">
                    <strong>0-1月龄 (新生儿):</strong> 按需喂养，母乳为主。每日奶量约 500-700ml。注意拍嗝，警惕生理性黄疸。出生15天后补充维生素D。
                </div>
                <div class="plan-item" style="margin-bottom: 10px; padding-bottom: 10px; border-bottom: 1px solid #eee;">
                    <strong>1-2月龄:</strong> 奶量逐渐增加至 700-900ml，间隔2-3小时。常出现肠绞痛，可尝试飞机抱、顺时针揉肚子。
                </div>
                <div class="plan-item" style="margin-bottom: 10px; padding-bottom: 10px; border-bottom: 1px solid #eee;">
                    <strong>3-4月龄:</strong> 逐渐形成规律作息。可能出现“厌奶期”，切勿强迫进食，可在半睡半醒时喂养。
                </div>
                <div class="plan-item" style="margin-bottom: 10px; padding-bottom: 10px; border-bottom: 1px solid #eee;">
                    <strong>5-6月龄:</strong> 准备添加辅食。第一口辅食应为富铁米粉。观察是否挺舌反射消失。奶量保持在 800ml 左右。
                </div>
            </div>
            <button class="outline" onclick="document.getElementById('plan-modal').style.display='none'" style="margin-top: 15px;">关闭</button>
        </div>
    </div>

    <script>
        // ================= 数据初始化 (LocalStorage) =================
        const defaultData = {
            babyName: "海宝宝", birthDate: "2026-01-01",
            feedLogs: [], diaperLogs: [], careLogs: {}, eduLogs: [], 
            healthLogs: [], vaccines: {}, todoLogs: [], growthLogs: [], albumLogs: [],
            tempLogs: [] // 新增体温记录
        };
        
        let appData = JSON.parse(localStorage.getItem('babyDiaryData_v2'));
        if (!appData) {
            // 兼容旧版本数据
            let oldData = JSON.parse(localStorage.getItem('babyDiaryData'));
            appData = oldData ? { ...defaultData, ...oldData } : defaultData;
            saveData();
        }
        
        // 兼容数据升级 (确保新增的 tempLogs 存在)
        if (!appData.tempLogs) {
            appData.tempLogs = [];
            saveData();
        }
        
        const VACCINE_LIST = [
            "卡介苗 (出生)", "乙肝疫苗 (出生/1月/6月)", "脊灰疫苗 (2/3/4月)", 
            "百白破 (3/4/5月)", "轮状病毒 (自费2/4/6月)", "肺炎13价 (自费)"
        ];

        // 获取当天日期格式 YYYY-MM-DD
        function getTodayStr() {
            return new Date().toISOString().split('T')[0];
        }
        function getNowTimeStr() {
            return new Date().toTimeString().slice(0,5);
        }
        function generateId() {
            return Date.now().toString() + Math.floor(Math.random()*1000);
        }

        // ================= 路由与导航 =================
        const navItems = document.querySelectorAll('.nav-item');
        const pages = document.querySelectorAll('.page');

        navItems.forEach(item => {
            item.addEventListener('click', () => {
                navItems.forEach(nav => nav.classList.remove('active'));
                item.classList.add('active');
                pages.forEach(p => p.classList.remove('active'));
                document.getElementById(item.dataset.target).classList.add('active');
                if(item.dataset.target === 'page-growth') drawGrowthChart();
            });
        });

        // ================= 全局功能 =================
        function saveData() {
            localStorage.setItem('babyDiaryData_v2', JSON.stringify(appData));
        }
        
        function deleteItem(type, id) {
            if(confirm("确定删除这条记录吗？")) {
                appData[type] = appData[type].filter(item => item.id !== id);
                saveData();
                renderAll();
            }
        }

        function renderAll() {
            renderDash();
            renderFeeding();
            renderDiaper();
            renderCare();
            renderEdu();
            renderTemperature(); // 渲染体温
            renderHealth();
            renderTodo();
            renderGrowth();
            renderAlbum();
        }

        // ================= 1. 仪表盘 =================
        function renderDash() {
            document.getElementById('app-title').innerText = `${appData.babyName}成长日记`;
            document.getElementById('dash-name').innerText = appData.babyName;
            
            if(appData.birthDate) {
                const birth = new Date(appData.birthDate);
                const now = new Date();
                const diffDays = Math.floor((now - birth) / (1000 * 60 * 60 * 24));
                let ageText = diffDays >= 0 ? `出生第 ${diffDays} 天` : '还在妈妈肚子里~';
                if(diffDays > 30) {
                    let m = Math.floor(diffDays / 30);
                    let d = diffDays % 30;
                    ageText += ` (${m}个月${d}天)`;
                }
                document.getElementById('dash-age').innerText = ageText;
            }

            const todayStr = getTodayStr();
            document.getElementById('dash-today').innerText = todayStr;

            // 统计今日奶量
            let todayFeeds = appData.feedLogs.filter(l => l.date === todayStr);
            let sumMl = todayFeeds.reduce((acc, l) => acc + (l.ml || 0), 0);
            document.getElementById('dash-sum-ml').innerText = `${sumMl} ml`;
            document.getElementById('dash-sum-feed').innerText = `${todayFeeds.length} 次`;

            // 统计今日尿布
            let todayDiapers = appData.diaperLogs.filter(l => l.date === todayStr);
            document.getElementById('dash-sum-diaper').innerText = `${todayDiapers.length} 次`;

            // 统计护理
            let todayCare = appData.careLogs[todayStr] || {};
            let d3ad = (todayCare.d3 ? "D3✅ " : "") + (todayCare.ad ? "AD✅" : "");
            document.getElementById('dash-sum-d3').innerText = d3ad || "未打卡";
            document.getElementById('dash-sum-d3').style.color = d3ad ? "var(--primary)" : "var(--text-muted)";
            
            let careCount = (todayCare.face ? 1:0) + (todayCare.bath ? 1:0) + (todayCare.hair ? 1:0);
            document.getElementById('dash-sum-care').innerText = careCount > 0 ? `完成 ${careCount} 项` : "未打卡";
        }

        // ================= 2. 奶量 =================
        function addFeeding() {
            const time = document.getElementById('feed-time').value;
            const type = document.getElementById('feed-type').value;
            const ml = document.getElementById('feed-ml').value;
            if(!time || !ml) return alert("请填写完整！");
            
            appData.feedLogs.push({ id: generateId(), date: getTodayStr(), time, type, ml: parseInt(ml) });
            saveData(); renderAll();
            document.getElementById('feed-ml').value = "";
        }
        function renderFeeding() {
            renderGroupedList('feeding-history', appData.feedLogs, 'feedLogs', (log) => 
                `<span>🕒 ${log.time} - ${log.type}</span><span style="color:var(--primary); font-weight:bold;">${log.ml} ml/g</span>`
            );
        }

        // ================= 3. 臭臭 =================
        function addDiaper() {
            const time = document.getElementById('diaper-time').value;
            const type = document.getElementById('diaper-type').value;
            const color = document.getElementById('diaper-color').value;
            const status = document.getElementById('diaper-status').value;
            const note = document.getElementById('diaper-note').value;
            if(!time) return alert("请选择时间！");
            
            appData.diaperLogs.push({ id: generateId(), date: getTodayStr(), time, type, color, status, note });
            saveData(); renderAll();
            document.getElementById('diaper-note').value = "";
        }
        function renderDiaper() {
            renderGroupedList('diaper-history', appData.diaperLogs, 'diaperLogs', (log) => 
                `<span>🕒 ${log.time} - ${log.type} (${log.status})</span><span style="font-size:12px; color:#888;">${log.color} ${log.note}</span>`
            );
        }

        // ================= 4. 护理 =================
        function renderCare() {
            const todayStr = getTodayStr();
            document.getElementById('care-date').innerText = todayStr;
            if(!appData.careLogs[todayStr]) appData.careLogs[todayStr] = {};
            const todayCare = appData.careLogs[todayStr];
            
            document.getElementById('care-d3').checked = !!todayCare.d3;
            document.getElementById('care-ad').checked = !!todayCare.ad;
            document.getElementById('care-face').checked = !!todayCare.face;
            document.getElementById('care-bath').checked = !!todayCare.bath;
            document.getElementById('care-hair').checked = !!todayCare.hair;
        }
        function saveCare() {
            const todayStr = getTodayStr();
            if(!appData.careLogs[todayStr]) appData.careLogs[todayStr] = {};
            appData.careLogs[todayStr] = {
                d3: document.getElementById('care-d3').checked,
                ad: document.getElementById('care-ad').checked,
                face: document.getElementById('care-face').checked,
                bath: document.getElementById('care-bath').checked,
                hair: document.getElementById('care-hair').checked,
            };
            saveData(); renderDash();
        }

        // ================= 5. 早教 =================
        function addEdu() {
            const date = document.getElementById('edu-date').value;
            const title = document.getElementById('edu-title').value;
            const note = document.getElementById('edu-note').value;
            if(!date || !title) return alert("请填写日期和标题！");
            appData.eduLogs.push({ id: generateId(), date, title, note });
            saveData(); renderAll();
            document.getElementById('edu-title').value = ""; document.getElementById('edu-note').value = "";
        }
        function renderEdu() {
            renderGroupedList('edu-history', appData.eduLogs, 'eduLogs', (log) => 
                `<div style="flex:1;"><strong>${log.title}</strong><div style="font-size:12px; color:var(--text-muted);">${log.note}</div></div>`
            );
        }

        // ================= 6. 健康与体温 =================
        function addTemperature() {
            const date = document.getElementById('temp-date').value;
            const time = document.getElementById('temp-time').value;
            const val = document.getElementById('temp-val').value;
            if(!date || !time || !val) return alert("请填写完整日期、时间和体温！");
            
            appData.tempLogs.push({ id: generateId(), date, time, val: parseFloat(val) });
            saveData(); renderAll();
            document.getElementById('temp-val').value = "";
        }
        function renderTemperature() {
            renderGroupedList('temp-history', appData.tempLogs, 'tempLogs', (log) => {
                let isFever = log.val >= 37.5;
                let color = isFever ? '#e7a5a5' : 'var(--primary)';
                return `<span style="flex:1;">🕒 ${log.time}</span><span style="color:${color}; font-weight:bold; font-size:16px;">${log.val} ℃ ${isFever ? '🤒' : ''}</span>`;
            });
        }

        function addHealth() {
            const date = document.getElementById('health-date').value;
            const symptom = document.getElementById('health-symptom').value;
            const note = document.getElementById('health-note').value;
            if(!date || !symptom) return alert("必填！");
            appData.healthLogs.push({ id: generateId(), date, symptom, note });
            saveData(); renderAll();
            document.getElementById('health-symptom').value = ""; document.getElementById('health-note').value = "";
        }
        function renderHealth() {
            // 渲染疫苗清单
            let vacHtml = '';
            VACCINE_LIST.forEach((vac, idx) => {
                let checked = appData.vaccines[idx] ? 'checked' : '';
                vacHtml += `<div class="check-item"><input type="checkbox" id="vac-${idx}" ${checked} onchange="toggleVac(${idx})"><label for="vac-${idx}">${vac}</label></div>`;
            });
            document.getElementById('vaccine-list').innerHTML = vacHtml;
            
            renderGroupedList('health-history', appData.healthLogs, 'healthLogs', (log) => 
                `<div style="flex:1;"><span style="color:#e7a5a5;">🤒 ${log.symptom}</span><div style="font-size:12px; color:var(--text-muted);">${log.note}</div></div>`
            );
        }
        function toggleVac(idx) {
            appData.vaccines[idx] = document.getElementById(`vac-${idx}`).checked;
            saveData();
        }

        // ================= 7. 待办 =================
        function addTodo() {
            const val = document.getElementById('todo-input').value;
            if(!val) return;
            appData.todoLogs.push({ id: generateId(), text: val, done: false });
            saveData(); renderTodo();
            document.getElementById('todo-input').value = "";
        }
        function toggleTodo(id) {
            let item = appData.todoLogs.find(t => t.id === id);
            if(item) { item.done = !item.done; saveData(); renderTodo(); }
        }
        function renderTodo() {
            let html = '';
            appData.todoLogs.forEach(t => {
                let style = t.done ? 'text-decoration: line-through; color: #999;' : '';
                html += `
                <div class="log-item">
                    <div style="flex:1; cursor:pointer; ${style}" onclick="toggleTodo('${t.id}')">
                        ${t.done ? '✅' : '⭕'} ${t.text}
                    </div>
                    <span class="del-btn" onclick="deleteItem('todoLogs', '${t.id}')">×</span>
                </div>`;
            });
            document.getElementById('todo-list').innerHTML = html || '<p style="color:#999; font-size:12px;">暂无待办事项</p>';
        }

        // ================= 8. 生长 =================
        function addGrowth() {
            const date = document.getElementById('growth-date').value;
            const h = parseFloat(document.getElementById('growth-height').value);
            const w = parseFloat(document.getElementById('growth-weight').value);
            if(!date || (!h && !w)) return alert("填入数据！");
            appData.growthLogs.push({ id: generateId(), date, h, w });
            saveData(); renderAll(); drawGrowthChart();
        }
        function renderGrowth() {
            let html = '';
            [...appData.growthLogs].sort((a,b)=>new Date(b.date)-new Date(a.date)).forEach(log => {
                html += `
                <div class="card" style="padding: 10px; margin-bottom: 8px;">
                    <div class="log-item" style="border:none; padding:0;">
                        <span>📅 ${log.date}</span>
                        <span>身高: ${log.h||'-'} cm | 体重: ${log.w||'-'} kg</span>
                        <span class="del-btn" onclick="deleteItem('growthLogs', '${log.id}')">×</span>
                    </div>
                </div>`;
            });
            document.getElementById('growth-history').innerHTML = html;
        }
        function drawGrowthChart() {
            const canvas = document.getElementById('growthCanvas');
            if(!canvas) return;
            const ctx = canvas.getContext('2d');
            const data = [...appData.growthLogs].sort((a,b)=>new Date(a.date)-new Date(b.date));
            
            // 响应式尺寸
            canvas.width = canvas.parentElement.clientWidth;
            canvas.height = canvas.parentElement.clientHeight;
            ctx.clearRect(0,0, canvas.width, canvas.height);
            
            if(data.length < 2) {
                ctx.fillStyle = "#999";
                ctx.font = "12px Arial";
                ctx.fillText("添加至少两条数据以生成曲线", 20, canvas.height/2);
                return;
            }

            const pad = 20;
            const w = canvas.width - pad*2;
            const h = canvas.height - pad*2;
            
            // 计算极值
            let maxH = Math.max(...data.map(d=>d.h||0));
            let minH = Math.min(...data.map(d=>d.h||999).filter(v=>v>0));
            let maxW = Math.max(...data.map(d=>d.w||0));
            let minW = Math.min(...data.map(d=>d.w||999).filter(v=>v>0));
            
            // 绘制函数
            function drawLine(key, color, max, min) {
                if(max === 0) return;
                ctx.beginPath();
                ctx.strokeStyle = color;
                ctx.lineWidth = 2;
                let range = (max - min) || 1;
                data.forEach((d, i) => {
                    if(!d[key]) return;
                    let x = pad + (i / (data.length - 1)) * w;
                    let y = pad + h - ((d[key] - min) / range) * h;
                    if(i===0) ctx.moveTo(x,y); else ctx.lineTo(x,y);
                    ctx.arc(x,y,3, 0, Math.PI*2);
                });
                ctx.stroke();
            }
            
            drawLine('h', '#9bb4d6', maxH, minH * 0.9); // 身高蓝
            drawLine('w', '#d69b9b', maxW, minW * 0.8); // 体重红
        }

        // ================= 9. 相册压缩 =================
        function handleImageUpload(e) {
            const file = e.target.files[0];
            const date = document.getElementById('album-date').value || getTodayStr();
            const note = document.getElementById('album-note').value;
            if (!file) return;
            
            const reader = new FileReader();
            reader.onload = function(event) {
                const img = new Image();
                img.onload = function() {
                    const canvas = document.createElement('canvas');
                    const ctx = canvas.getContext('2d');
                    const MAX = 400; // 最大尺寸，严格控制以防爆栈
                    let w = img.width, h = img.height;
                    if (w > MAX || h > MAX) {
                        if (w > h) { h *= MAX/w; w = MAX; }
                        else { w *= MAX/h; h = MAX; }
                    }
                    canvas.width = w; canvas.height = h;
                    ctx.drawImage(img, 0, 0, w, h);
                    
                    // 高度压缩 0.6
                    const base64 = canvas.toDataURL('image/jpeg', 0.6);
                    appData.albumLogs.push({ id: generateId(), date, note, img: base64 });
                    saveData(); renderAlbum();
                    document.getElementById('album-note').value = "";
                }
                img.src = event.target.result;
            }
            reader.readAsDataURL(file);
        }
        function renderAlbum() {
            const container = document.getElementById('album-history');
            container.innerHTML = '';
            
            const grouped = groupByDate(appData.albumLogs);
            for (const [date, logs] of Object.entries(grouped)) {
                const details = document.createElement('details');
                details.open = true;
                
                let gridHtml = logs.map(log => `
                    <div class="photo-card">
                        <img src="${log.img}">
                        <div class="photo-del" onclick="deleteItem('albumLogs', '${log.id}')">×</div>
                        ${log.note ? `<p>${log.note}</p>` : ''}
                    </div>
                `).join('');

                details.innerHTML = `
                    <summary>${date} <span style="font-weight:normal; font-size:12px;">共 ${logs.length} 张</span></summary>
                    <div class="details-content photo-grid">
                        ${gridHtml}
                    </div>
                `;
                container.appendChild(details);
            }
        }

        // ================= 辅助函数 =================
        function groupByDate(arr) {
            const grouped = {};
            [...arr].sort((a,b) => new Date(b.date) - new Date(a.date)).forEach(log => {
                if(!grouped[log.date]) grouped[log.date] = [];
                grouped[log.date].push(log);
            });
            return grouped;
        }

        function renderGroupedList(containerId, dataArr, dataKey, contentFn) {
            const container = document.getElementById(containerId);
            container.innerHTML = '';
            const grouped = groupByDate(dataArr);
            for (const [date, logs] of Object.entries(grouped)) {
                const details = document.createElement('details');
                if (date === getTodayStr()) details.open = true;
                
                details.innerHTML = `
                    <summary>${date} <span style="font-weight:normal; font-size:12px;">共 ${logs.length} 条</span></summary>
                    <div class="details-content">
                        ${logs.map(log => `
                            <div class="log-item">
                                ${contentFn(log)}
                                <span class="del-btn" onclick="deleteItem('${dataKey}', '${log.id}')">×</span>
                            </div>
                        `).join('')}
                    </div>
                `;
                container.appendChild(details);
            }
        }

        function filterPlans() {
            let val = document.getElementById('plan-search').value.toLowerCase();
            let items = document.querySelectorAll('.plan-item');
            items.forEach(item => {
                item.style.display = item.innerText.toLowerCase().includes(val) ? "block" : "none";
            });
        }

        // ================= 设置与数据共享 =================
        function openSettings() {
            document.getElementById('setting-name').value = appData.babyName;
            document.getElementById('setting-birth').value = appData.birthDate;
            document.getElementById('settings-modal').style.display = 'flex';
        }
        function closeSettings() { document.getElementById('settings-modal').style.display = 'none'; }
        
        function saveSettings() {
            appData.babyName = document.getElementById('setting-name').value || "宝宝";
            appData.birthDate = document.getElementById('setting-birth').value;
            saveData(); renderAll(); closeSettings();
        }

        function exportData() {
            const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(appData));
            const a = document.createElement('a');
            a.href = dataStr;
            a.download = `${appData.babyName}日记备份_${getTodayStr()}.json`;
            document.body.appendChild(a); a.click(); a.remove();
        }

        function importData(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const imported = JSON.parse(e.target.result);
                    if(imported && imported.babyName) {
                        appData = imported; saveData(); renderAll(); alert("数据同步成功！"); closeSettings();
                    }
                } catch(err) { alert("文件格式错误，导入失败。"); }
            };
            reader.readAsText(file);
        }

        function clearAllData() {
            if(confirm("⚠️ 警告：这将永久删除所有记录、照片和设置！确定要清空吗？")) {
                localStorage.removeItem('babyDiaryData_v2');
                localStorage.removeItem('babyDiaryData'); // 兼顾旧版
                location.reload();
            }
        }

        // ================= 初始化 =================
        document.getElementById('feed-time').value = getNowTimeStr();
        document.getElementById('diaper-time').value = getNowTimeStr();
        document.getElementById('edu-date').value = getTodayStr();
        document.getElementById('health-date').value = getTodayStr();
        document.getElementById('temp-date').value = getTodayStr();
        document.getElementById('temp-time').value = getNowTimeStr();
        document.getElementById('growth-date').value = getTodayStr();
        document.getElementById('album-date').value = getTodayStr();
        
        // Resize 重新画图表以适应屏幕
        window.addEventListener('resize', drawGrowthChart);
        
        renderAll();
    </script>
</body>
</html>
