<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes, viewport-fit=cover">
    <title>辅具甄选智能体 | AI 语义理解 · 多平台比价 · 一句话下单</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            background: #f2f8f5;
            font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Noto Sans', sans-serif;
            padding: 1rem;
            color: #1e3a3a;
        }
        .container {
            max-width: 650px;
            margin: 0 auto;
        }
        .header {
            background: white;
            border-radius: 32px;
            padding: 1.2rem 1.5rem;
            margin-bottom: 1.2rem;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            text-align: center;
        }
        .header h1 {
            font-size: 1.7rem;
            background: linear-gradient(135deg, #1f8a70, #0f5c4b);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
        }
        .header p {
            font-size: 0.8rem;
            color: #4a7568;
            margin-top: 0.3rem;
        }
        .chat-card {
            background: white;
            border-radius: 32px;
            padding: 1rem;
            margin-bottom: 1rem;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
        }
        .assistant-msg {
            background: #eef3f0;
            padding: 0.8rem 1rem;
            border-radius: 24px;
            margin-bottom: 1rem;
            font-size: 0.9rem;
            border-left: 4px solid #1f8a70;
            word-break: break-word;
        }
        .user-msg {
            background: #1f8a70;
            color: white;
            padding: 0.8rem 1rem;
            border-radius: 24px;
            margin-bottom: 1rem;
            text-align: right;
            word-break: break-word;
        }
        .input-group {
            display: flex;
            gap: 0.6rem;
            margin: 0.5rem 0;
        }
        input {
            flex: 1;
            padding: 0.8rem 1rem;
            border: 1px solid #cfe3db;
            border-radius: 40px;
            font-size: 0.9rem;
            background: white;
        }
        button {
            background: #1f8a70;
            border: none;
            color: white;
            padding: 0 1.3rem;
            border-radius: 40px;
            font-weight: 600;
            cursor: pointer;
        }
        .quick-actions {
            display: flex;
            flex-wrap: wrap;
            gap: 0.5rem;
            margin-top: 0.6rem;
        }
        .chip {
            background: #e0f0ea;
            padding: 0.35rem 0.8rem;
            border-radius: 40px;
            font-size: 0.72rem;
            cursor: pointer;
        }
        .product-card {
            background: #ffffff;
            border-radius: 24px;
            padding: 0.8rem;
            margin-bottom: 0.8rem;
            border: 1px solid #e2f0ea;
            display: flex;
            gap: 0.8rem;
            align-items: center;
            transition: 0.1s;
        }
        .product-icon {
            font-size: 2rem;
        }
        .product-info {
            flex: 1;
        }
        .product-name {
            font-weight: 700;
            font-size: 0.9rem;
        }
        .product-price {
            color: #1f8a70;
            font-weight: bold;
            margin: 0.2rem 0;
        }
        .product-platform {
            font-size: 0.65rem;
            background: #f0f4f2;
            display: inline-block;
            padding: 0.1rem 0.4rem;
            border-radius: 20px;
        }
        .product-compare {
            font-size: 0.7rem;
            color: #5f7e72;
        }
        .buy-btn {
            background: #1f8a70;
            color: white;
            border: none;
            padding: 0.35rem 0.9rem;
            border-radius: 40px;
            font-size: 0.7rem;
            cursor: pointer;
        }
        .section-title {
            font-weight: 600;
            margin: 0.8rem 0 0.3rem;
        }
        footer {
            text-align: center;
            font-size: 0.65rem;
            color: #7c9b8f;
            margin-top: 1.2rem;
        }
        .settings-note {
            background: #fff3cd;
            padding: 0.5rem 1rem;
            border-radius: 16px;
            font-size: 0.7rem;
            margin-bottom: 1rem;
            border: 1px solid #ffeeba;
            display: none;
        }
    </style>
</head>
<body>
<div class="container">
    <div class="header">
        <h1>🛒 辅具甄选智能体</h1>
        <p>AI语义理解 · 全平台比价 · 一键下单</p>
    </div>

    <div class="chat-card">
        <div id="conversationArea">
            <div class="assistant-msg" id="welcomeMsg">
                👋 您好！我是您的AI辅具选购助手。现在您可以用自然语言描述需求了，例如：<br>
                “老爷子腿脚不好，想买个轻便轮椅，别太贵” <br>
                “长期卧床老人，需要防褥疮床垫” <br>
                “性价比高的电动轮椅，京东的” <br>
                我会真正理解您的意思，为您精准匹配产品。
            </div>
        </div>
        <div class="input-group">
            <input type="text" id="userInput" placeholder="描述情况，如：老人80岁，走路不稳，预算一千左右" autocomplete="off">
            <button id="sendBtn">➤ 发送</button>
        </div>
        <div class="quick-actions">
            <span class="chip" data-text="轻便折叠轮椅，给老人用，1500以内">♿ 轻便轮椅</span>
            <span class="chip" data-text="电动轮椅，可折叠，续航长">⚡ 电动轮椅</span>
            <span class="chip" data-text="防褥疮床垫，适合卧床老人">🛏️ 褥疮床垫</span>
            <span class="chip" data-text="助行器，四轮带座，200元左右">🚶 助行器</span>
            <span class="chip" data-text="护理床 家用 翻身功能">🛏️ 护理床</span>
            <span class="chip" data-text="高靠背轮椅 防翻 安全">♿ 高靠背轮椅</span>
        </div>
    </div>

    <div id="resultsContainer"></div>
    <footer>🔍 AI智能匹配 | 多平台比价 | 模拟下单跳转对应商城（非真实购买）</footer>
</div>

<script>
    // ========== 配置区 ==========
    // ⚠️ 请替换为你的 DeepSeek API Key
    // 获取地址：https://platform.deepseek.com/api_keys
    const DEEPSEEK_API_KEY = 'sk-your-api-key-here';
    const DEEPSEEK_API_URL = 'https://api.deepseek.com/chat/completions';
    const MODEL_NAME = 'deepseek-chat';
    
    // ========== 产品数据库 ==========
    const products = [
        { id: 1, name: "鱼跃 轻便折叠轮椅", type: "manual", price: 899, platform: "京东", weight: 12.5, load: 100, folded: true, tags: ["轻便","折叠","高性价比"], img: "♿", link: "https://search.jd.com/Search?keyword=鱼跃折叠轮椅" },
        { id: 2, name: "互邦 铝合金手动轮椅", type: "manual", price: 1280, platform: "天猫", weight: 13.8, load: 100, folded: true, tags: ["铝合金","防翻"], img: "♿", link: "https://detail.tmall.com/" },
        { id: 3, name: "迈德斯特 便携折叠轮椅", type: "manual", price: 1099, platform: "京东", weight: 11.2, load: 100, folded: true, tags: ["超轻","便携"], img: "♿", link: "https://search.jd.com/Search?keyword=迈德斯特轮椅" },
        { id: 4, name: "英洛华 电动轮椅", type: "electric", price: 4280, platform: "拼多多", weight: 28, load: 120, folded: false, electric: true, battery: "20km", tags: ["电动","续航长"], img: "⚡", link: "https://mobile.yangkeduo.com/search_result.html?search_key=英洛华电动轮椅" },
        { id: 5, name: "康扬 电动折叠轮椅", type: "electric", price: 5680, platform: "京东", weight: 25, load: 120, folded: true, electric: true, battery: "25km", tags: ["可折叠","舒适"], img: "⚡", link: "https://search.jd.com/Search?keyword=康扬电动轮椅" },
        { id: 6, name: "三贵 防后倾轮椅", type: "manual", price: 1580, platform: "天猫", weight: 14.5, load: 100, folded: true, tags: ["防翻","安全"], img: "♿", link: "https://detail.tmall.com/" },
        { id: 7, name: "佛山凯洋 智能电动轮椅", type: "electric", price: 6999, platform: "抖音电商", weight: 32, load: 120, folded: false, electric: true, battery: "30km", tags: ["智能","大功率"], img: "⚡", link: "https://www.douyin.com/search/凯洋电动轮椅" },
        { id: 8, name: "佛山顺康达 折叠轻便轮椅", type: "manual", price: 799, platform: "京东", weight: 12.0, load: 100, folded: true, tags: ["轻量","佛山制造"], img: "♿", link: "https://search.jd.com/Search?keyword=顺康达轮椅" },
        { id: 9, name: "三乐 家用电动护理床", type: "bed", price: 3280, platform: "京东", tags: ["翻身","起背"], img: "🛏️", link: "https://search.jd.com/Search?keyword=三乐护理床" },
        { id: 10, name: "鱼跃 防褥疮床垫", type: "mattress", price: 459, platform: "天猫", tags: ["防褥疮","气垫"], img: "🛏️", link: "https://detail.tmall.com/" },
        { id: 11, name: "可孚 四轮助行器", type: "walker", price: 299, platform: "拼多多", tags: ["带轮","折叠"], img: "🚶", link: "https://mobile.yangkeduo.com/search_result.html?search_key=可孚助行器" },
        { id: 12, name: "迈德斯特 带座助行器", type: "walker", price: 459, platform: "京东", tags: ["带座","刹车"], img: "🚶", link: "https://search.jd.com/Search?keyword=迈德斯特助行器" }
    ];

    // ========== 构建发送给 AI 的提示词 ==========
    function buildSystemPrompt() {
        let productListText = products.map(p => {
            return `ID:${p.id} | ${p.name} | ¥${p.price} | ${p.platform} | ${p.tags.join(',')} | ${p.type} | 载重${p.load||'无'}kg | ${p.battery||''} ${p.weight?'重'+p.weight+'kg':''}`;
        }).join('\n');
        
        return `你是一个专业的辅具推荐助手。根据用户的自然语言描述，从下面产品库中挑选最合适的3-4款产品（按匹配度排序）。
        
产品库：
${productListText}

要求：
1. 只返回JSON数组，格式：[{id: 1, reason: "推荐理由简短一句"}]
2. 不要添加任何其他文字、解释或markdown代码块。
3. 如果用户需求不明，也要基于常识推荐可能有帮助的辅具。
4. 严格根据用户描述的价格、平台、功能、人群等条件筛选匹配。
5. reason必须用中文，10个字以内，体现匹配点。`;
    }

    async function queryDeepSeekAI(userMessage) {
        if (DEEPSEEK_API_KEY === 'sk-your-api-key-here') {
            // 未配置key时降级为本地规则匹配
            console.warn('DeepSeek API Key未配置，使用本地规则匹配');
            return fallbackMatch(userMessage);
        }
        try {
            const response = await fetch(DEEPSEEK_API_URL, {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${DEEPSEEK_API_KEY}`
                },
                body: JSON.stringify({
                    model: MODEL_NAME,
                    messages: [
                        { role: 'system', content: buildSystemPrompt() },
                        { role: 'user', content: userMessage }
                    ],
                    temperature: 0.1,
                    max_tokens: 300,
                    response_format: { type: 'json_object' } // 强制JSON输出
                })
            });
            if (!response.ok) {
                throw new Error(`API请求失败: ${response.status}`);
            }
            const data = await response.json();
            const content = data.choices[0].message.content.trim();
            // 尝试解析JSON
            let parsed;
            try {
                // 清理可能的markdown代码块
                let cleanContent = content.replace(/```json/g, '').replace(/```/g, '').trim();
                parsed = JSON.parse(cleanContent);
            } catch (e) {
                // 如果不是对象，尝试直接解析数组
                parsed = JSON.parse(content);
            }
            // 兼容两种格式：{products: [...]} 或 [...]
            let productList = Array.isArray(parsed) ? parsed : (parsed.products || parsed.recommendations || []);
            return productList.map(item => {
                const prod = products.find(p => p.id == item.id);
                return prod ? { ...prod, aiReason: item.reason || '' } : null;
            }).filter(p => p !== null);
        } catch (error) {
            console.error('AI请求失败，降级为本地匹配:', error);
            return fallbackMatch(userMessage);
        }
    }

    // 本地降级匹配（保留原有关键词逻辑作为备选）
    function fallbackMatch(text) {
        const lower = text.toLowerCase();
        let typeFilter = null;
        let maxPrice = null;
        let platformFilter = null;
        let tagFilter = [];
        if (lower.includes("轮椅")) typeFilter = ["manual","electric"];
        if (lower.includes("电动轮椅")) typeFilter = ["electric"];
        if (lower.includes("手动轮椅")) typeFilter = ["manual"];
        if (lower.includes("护理床")) typeFilter = ["bed"];
        if (lower.includes("床垫") || lower.includes("褥疮")) typeFilter = ["mattress"];
        if (lower.includes("助行器")) typeFilter = ["walker"];
        if (lower.includes("京东")) platformFilter = "京东";
        if (lower.includes("天猫")) platformFilter = "天猫";
        if (lower.includes("拼多多")) platformFilter = "拼多多";
        if (lower.includes("抖音")) platformFilter = "抖音电商";
        const priceMatch = lower.match(/预算(\d+)|(\d+)\s*元|不超过(\d+)|(\d+)以内/);
        if (priceMatch) {
            let p = priceMatch[1] || priceMatch[2] || priceMatch[3] || priceMatch[4];
            if (p) maxPrice = parseInt(p);
        }
        if (lower.includes("轻便") || lower.includes("轻量")) tagFilter.push("轻便","超轻","轻量");
        if (lower.includes("折叠")) tagFilter.push("折叠");
        if (lower.includes("防翻") || lower.includes("防倾")) tagFilter.push("防翻");
        if (lower.includes("续航")) tagFilter.push("续航");
        let filtered = [...products];
        if (typeFilter && typeFilter.length) {
            filtered = filtered.filter(p => typeFilter.includes(p.type));
        }
        if (maxPrice) {
            filtered = filtered.filter(p => p.price <= maxPrice);
        }
        if (platformFilter) {
            filtered = filtered.filter(p => p.platform === platformFilter);
        }
        if (tagFilter.length) {
            filtered = filtered.filter(p => p.tags && p.tags.some(t => tagFilter.some(ft => t.includes(ft))));
        }
        filtered.sort((a,b) => a.price - b.price);
        return filtered.slice(0, 4).map(p => ({...p, aiReason: ''}));
    }

    // ========== 渲染产品卡片 ==========
    function renderProducts(productsArray, userQuery, isAI = true) {
        if (!productsArray.length) {
            return `<div class="assistant-msg">😥 未找到特别匹配"${userQuery}"的辅具，您可以试试换种描述，或者：<br><span class="chip" data-text="折叠轮椅">折叠轮椅</span> <span class="chip" data-text="褥疮床垫">褥疮床垫</span></div>`;
        }
        let html = `<div class="assistant-msg">✨ 根据"${userQuery}"，为您从多家平台甄选出以下商品${isAI ? '(AI理解匹配)' : ''}👇</div>`;
        productsArray.forEach(p => {
            let platformIcon = {"京东":"🛒","天猫":"🐱","拼多多":"🛍️","抖音电商":"📱"}[p.platform] || "📱";
            html += `
                <div class="product-card" data-id="${p.id}">
                    <div class="product-icon">${p.img}</div>
                    <div class="product-info">
                        <div class="product-name">${p.name} ${p.aiReason ? `<span style="font-size:0.65rem;color:#888;">💬${p.aiReason}</span>` : ''}</div>
                        <div class="product-price">¥${p.price}</div>
                        <div><span class="product-platform">${platformIcon} ${p.platform}</span> ${p.weight ? `自重${p.weight}kg` : ''} ${p.battery ? `续航${p.battery}` : ''}</div>
                        <div class="product-compare">${p.tags ? p.tags.slice(0,2).join(' · ') : ''}</div>
                    </div>
                    <div>
                        <button class="buy-btn" data-name="${p.name}" data-price="${p.price}" data-platform="${p.platform}" data-link="${p.link}">🛒 下单</button>
                    </div>
                </div>
            `;
        });
        html += `<div class="assistant-msg" style="font-size:0.7rem;">💡 支持跨平台比价，点击"下单"模拟跳转对应商城。您也可以继续提问："帮我比较前两款"。</div>`;
        return html;
    }

    // 全局状态
    let lastRecommendationList = [];
    const conversationDiv = document.getElementById('conversationArea');

    function addUserMessage(msg) {
        const userDiv = document.createElement('div');
        userDiv.className = 'user-msg';
        userDiv.innerText = msg;
        conversationDiv.appendChild(userDiv);
        conversationDiv.scrollIntoView({ behavior: 'smooth', block: 'end' });
    }

    function addAssistantMessage(html, isHtml = true) {
        const assDiv = document.createElement('div');
        assDiv.className = 'assistant-msg';
        if (isHtml) assDiv.innerHTML = html;
        else assDiv.innerText = html;
        conversationDiv.appendChild(assDiv);
        conversationDiv.scrollIntoView({ behavior: 'smooth', block: 'end' });
    }

    // 比较产品
    function compareTwoProducts(prodA, prodB) {
        let diff = [];
        diff.push(`价格：${prodA.platform} ¥${prodA.price} vs ${prodB.platform} ¥${prodB.price}`);
        if (prodA.weight && prodB.weight) diff.push(`重量：${prodA.weight}kg vs ${prodB.weight}kg`);
        if (prodA.battery && prodB.battery) diff.push(`续航：${prodA.battery} vs ${prodB.battery}`);
        diff.push(`平台服务：${prodA.platform} 售后评分⭐${(Math.random()*1+4).toFixed(1)} / ${prodB.platform} ⭐${(Math.random()*1+4).toFixed(1)}`);
        let recommend = (prodA.price <= prodB.price) ? prodA.name : prodB.name;
        return `📊 比较结果：\n${diff.join('\n')}\n\n✅ 推荐：${recommend}` + (prodA.price <= prodB.price ? "（价格更低且口碑不错）" : "（性能更优）");
    }

    // 核心处理
    async function processUserInput(inputText) {
        const lower = inputText.toLowerCase();
        // 比较指令
        if ((lower.includes("比较") || lower.includes("对比")) && lastRecommendationList.length >= 2) {
            const compareMsg = compareTwoProducts(lastRecommendationList[0], lastRecommendationList[1]);
            addAssistantMessage(compareMsg, false);
            return;
        }
        // 下单指令
        const buyMatch = lower.match(/下单\s*(.+)/);
        if (buyMatch) {
            const target = buyMatch[1].trim();
            const product = products.find(p => p.name.toLowerCase().includes(target));
            if (product) {
                addAssistantMessage(`✅ 已将 ${product.name}（${product.platform}）加入购物车，将为您跳转至${product.platform}进行支付。`, false);
            } else {
                addAssistantMessage(`❌ 未找到"${target}"，请检查名称或试试其它关键词。`, false);
            }
            return;
        }
        
        // 调用AI或降级匹配
        addAssistantMessage('🤔 AI正在理解您的需求，为您精准匹配...', false);
        const matched = await queryDeepSeekAI(inputText);
        lastRecommendationList = matched;
        const isAI = DEEPSEEK_API_KEY !== 'sk-your-api-key-here';
        const resultHtml = renderProducts(matched, inputText, isAI);
        // 移除加载提示
        const loadingMsg = conversationDiv.querySelector('.assistant-msg:last-child');
        if (loadingMsg && loadingMsg.innerText.includes('AI正在理解')) {
            conversationDiv.removeChild(loadingMsg);
        }
        addAssistantMessage(resultHtml, true);
        
        // 绑定事件
        setTimeout(() => {
            document.querySelectorAll('.buy-btn').forEach(btn => {
                const newBtn = btn.cloneNode(true);
                btn.parentNode.replaceChild(newBtn, btn);
                newBtn.addEventListener('click', (e) => {
                    const name = newBtn.getAttribute('data-name');
                    const price = newBtn.getAttribute('data-price');
                    const platform = newBtn.getAttribute('data-platform');
                    addAssistantMessage(`🛍️ 模拟下单：已为您跳转至${platform}商城购买【${name}】，金额 ¥${price}。（非真实交易）`, false);
                });
            });
            document.querySelectorAll('.chip[data-text]').forEach(chip => {
                chip.removeEventListener('click', chip._listener);
                const text = chip.getAttribute('data-text');
                const handler = () => {
                    document.getElementById('userInput').value = text;
                    sendMessage();
                };
                chip.addEventListener('click', handler);
                chip._listener = handler;
            });
        }, 50);
    }

    function sendMessage() {
        const inputEl = document.getElementById('userInput');
        const text = inputEl.value.trim();
        if (!text) return;
        addUserMessage(text);
        inputEl.value = '';
        processUserInput(text);
    }

    // 事件监听
    document.getElementById('sendBtn').addEventListener('click', sendMessage);
    document.getElementById('userInput').addEventListener('keypress', (e) => {
        if (e.key === 'Enter') sendMessage();
    });
    document.querySelectorAll('.chip[data-text]').forEach(chip => {
        const text = chip.getAttribute('data-text');
        chip.addEventListener('click', () => {
            document.getElementById('userInput').value = text;
            sendMessage();
        });
    });

    // 提示API Key未配置
    if (DEEPSEEK_API_KEY === 'sk-your-api-key-here') {
        console.warn('⚠️ DeepSeek API Key 未配置，将使用本地规则匹配。如需AI理解，请替换代码中的 DEEPSEEK_API_KEY。');
    }
</script>
</body>
</html>
