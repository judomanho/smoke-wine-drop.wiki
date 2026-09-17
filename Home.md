Welcome to the smoke-wine-drop wiki!
<!DOCTYPE html>
<html lang="zh-Hant-HK">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>成癮物質對人體器官與疾病的網狀影響圖</title>
    <style>
        :root {
            --bg-color: #f4f7f6;
            --card-bg: #ffffff;
            --text-main: #2c3e50;
            --smoke-color: #7f8c8d;
            --alcohol-color: #e67e22;
            --drug-color: #9b59b6;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            line-height: 1.6;
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            margin-bottom: 40px;
            border-bottom: 2px solid #ddd;
            padding-bottom: 20px;
        }

        h1 {
            color: #c0392b;
            margin-bottom: 10px;
        }

        /* 頂部圖例 */
        .legend {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-bottom: 30px;
            font-weight: bold;
        }

        .badge {
            padding: 6px 14px;
            border-radius: 20px;
            color: white;
            font-size: 0.9em;
        }

        .badge-smoke { background-color: var(--smoke-color); }
        .badge-alcohol { background-color: var(--alcohol-color); }
        .badge-drug { background-color: var(--drug-color); }

        /* 網格布局 */
        .network-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 25px;
        }

        /* 系統卡片 */
        .system-card {
            background: var(--card-bg);
            border-radius: 12px;
            padding: 24px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            border-top: 5px solid #bdc3c7;
            transition: transform 0.2s;
        }

        .system-card:hover {
            transform: translateY(-5px);
        }

        .system-title {
            font-size: 1.3em;
            font-weight: bold;
            margin-top: 0;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
            color: #34495e;
            border-bottom: 1px solid #eee;
            padding-bottom: 10px;
        }

        .organ-block {
            margin-bottom: 15px;
        }

        .organ-name {
            font-weight: bold;
            color: #16a085;
            margin-bottom: 5px;
        }

        /* 網狀連結條目 */
        .impact-item {
            margin-bottom: 10px;
            padding-left: 12px;
            border-left: 3px solid #ddd;
        }

        .impact-item.smoke { border-left-color: var(--smoke-color); }
        .impact-item.alcohol { border-left-color: var(--alcohol-color); }
        .impact-item.drug { border-left-color: var(--drug-color); }

        .type-tag {
            font-size: 0.75em;
            padding: 2px 6px;
            border-radius: 4px;
            color: white;
            font-weight: bold;
            margin-right: 5px;
            vertical-align: middle;
        }

        .symptom {
            font-size: 0.9em;
            color: #555;
        }

        .disease {
            font-weight: bold;
            color: #c0392b;
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>🚬 🍺 💉 三大成癮物質對身體之網狀影響</h1>
        <p>本網頁呈現吸煙、喝酒、吸毒對人體各系統器官、具體病徵與疾病名稱的交織損害關係。</p>
    </header>

    <!-- 圖例 -->
    <div class="legend">
        <span class="badge badge-smoke">🚬 吸煙影響</span>
        <span class="badge badge-alcohol">🍺 喝酒影響</span>
        <span class="badge badge-drug">💉 吸毒影響</span>
    </div>

    <!-- 網狀核心網格 -->
    <div class="network-grid">

        <!-- 1. 中樞神經與大腦 -->
        <div class="system-card" style="border-top-color: #3498db;">
            <div class="system-title">🧠 中樞神經與大腦系統</div>
            <div class="organ-block">
                <div class="organ-name">大腦皮質、海馬體及神經傳導</div>
                
                <div class="impact-item smoke">
                    <span class="type-tag badge-smoke">煙</span>
                    <span class="symptom">病徵：記憶力慢性衰退、專注力下降。</span><br>
                    <span class="disease">→ 病名：血管性痴呆症</span>
                </div>
                
                <div class="impact-item alcohol">
                    <span class="type-tag badge-alcohol">酒</span>
                    <span class="symptom">病徵：步態不穩、神智不清、虛構記憶。</span><br>
                    <span class="disease">→ 病名：韋尼克-科薩科夫症候群、酒精性腦病</span>
                </div>
                
                <div class="impact-item drug">
                    <span class="type-tag badge-drug">毒</span>
                    <span class="symptom">病徵：思覺失調、強烈幻聽、被害妄想。</span><br>
                    <span class="disease">→ 病名：物質誘發的精神障礙</span>
                </div>
            </div>
        </div>

        <!-- 2. 心血管系統 -->
        <div class="system-card" style="border-top-color: #e74c3c;">
            <div class="system-title">🫀 心血管系統</div>
            <div class="organ-block">
                <div class="organ-name">心臟與全身動脈血管</div>
                
                <div class="impact-item smoke">
                    <span class="type-tag badge-smoke">煙</span>
                    <span class="symptom">病徵：胸悶、慢性高血壓、下肢冰冷麻痺。</span><br>
                    <span class="disease">→ 病名：冠狀動脈心臟病、動脈粥樣硬化</span>
                </div>
                
                <div class="impact-item alcohol">
                    <span class="type-tag badge-alcohol">酒</span>
                    <span class="symptom">病徵：心悸、慢性心力衰竭、下肢水腫。</span><br>
                    <span class="disease">→ 病名：酒精性心肌病、心房顫動</span>
                </div>
                
                <div class="impact-item drug">
                    <span class="type-tag badge-drug">毒</span>
                    <span class="symptom">病徵：血壓突發性暴增、急性劇烈胸痛。</span><br>
                    <span class="disease">→ 病名：急性心肌梗塞、主動脈剝離</span>
                </div>
            </div>
        </div>

        <!-- 3. 呼吸系統 -->
        <div class="system-card" style="border-top-color: #2ecc71;">
            <div class="system-title">🫁 呼吸系統</div>
            <div class="organ-block">
                <div class="organ-name">氣管、支氣管與肺泡</div>
                
                <div class="impact-item smoke">
                    <span class="type-tag badge-smoke">煙</span>
                    <span class="symptom">病徵：長期慢性咳嗽、咳痰、活動後極度氣喘。</span><br>
                    <span class="disease">→ 病名：慢性阻塞性肺病 (COPD)、肺癌</span>
                </div>
                
                <div class="impact-item alcohol">
                    <span class="type-tag badge-alcohol">酒</span>
                    <span class="symptom">病徵：吞嚥反射削弱導致高燒、劇烈咳嗽、膿痰。</span><br>
                    <span class="disease">→ 病名：吸入性肺炎</span>
                </div>
                
                <div class="impact-item drug">
                    <span class="type-tag badge-drug">毒</span>
                    <span class="symptom">病徵：呼吸中樞受抑制、呼吸微弱甚至暫停。</span><br>
                    <span class="disease">→ 病名：急性呼吸衰竭、肺纖維化</span>
                </div>
            </div>
        </div>

        <!-- 4. 消化與代謝系統 -->
        <div class="system-card" style="border-top-color: #f1c40f;">
            <div class="system-title">🪵 消化與代謝系統</div>
            <div class="organ-block">
                <div class="organ-name">肝臟、胃與胰臟</div>
                
                <div class="impact-item alcohol">
                    <span class="type-tag badge-alcohol">酒</span>
                    <span class="symptom">病徵：黃疸、腹水、右上腹脹痛、後背放射性劇痛。</span><br>
                    <span class="disease">→ 病名：肝硬化、肝細胞癌、急性胰臟炎</span>
                </div>
                
                <div class="impact-item drug">
                    <span class="type-tag badge-drug">毒</span>
                    <span class="symptom">病徵：（共用針具感染）極度疲倦、厭食、皮膚發黃。</span><br>
                    <span class="disease">→ 病名：乙型/丙型病毒性肝炎</span>
                </div>
                
                <div class="impact-item smoke">
                    <span class="type-tag badge-smoke">煙</span>
                    <span class="symptom">病徵：胃灼熱、上腹部空腹時疼痛、解黑便。</span><br>
                    <span class="disease">→ 病名：胃潰瘍出血</span>
                </div>
            </div>
        </div>

        <!-- 5. 泌尿與生殖系統 -->
        <div class="system-card" style="border-top-color: #9b59b6;">
            <div class="system-title">💧 泌尿與生殖系統</div>
            <div class="organ-block">
                <div class="organ-name">膀胱、腎臟與生殖器官</div>
                
                <div class="impact-item drug">
                    <span class="type-tag badge-drug">毒</span>
                    <span class="symptom">病徵（特指K仔）：極度頻尿（數分鐘一次）、排尿刺痛、血尿。</span><br>
                    <span class="disease">→ 病名：氯胺酮相關性膀胱炎（K仔膀胱）</span>
                </div>
                
                <div class="impact-item smoke">
                    <span class="type-tag badge-smoke">煙</span>
                    <span class="symptom">病徵：無痛性血尿、男性勃起功能障礙。</span><br>
                    <span class="disease">→ 病名：膀胱癌、勃起功能障礙 (ED)</span>
                </div>
                
                <div class="impact-item alcohol">
                    <span class="type-tag badge-alcohol">酒</span>
                    <span class="symptom">病徵：精子質量下降、生殖荷爾蒙失調。</span><br>
                    <span class="disease">→ 病名：不育症</span>
                </div>
            </div>
        </div>

        <!-- 6. 口腔與五官系統 -->
        <div class="system-card" style="border-top-color: #16a085;">
            <div class="system-title">👄 口腔與五官系統</div>
            <div class="organ-block">
                <div class="organ-name">牙齒、牙齦與口腔黏膜</div>
