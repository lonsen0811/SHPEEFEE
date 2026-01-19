<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>蝦皮建議售價對照表</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .card { border-radius: 1rem; transition: all 0.3s ease; }
        input::-webkit-outer-spin-button, input::-webkit-inner-spin-button { -webkit-appearance: none; margin: 0; }
    </style>
</head>
<body class="bg-slate-50 py-10 px-4">

    <div class="max-w-4xl mx-auto">
        <div class="bg-white p-8 rounded-2xl shadow-lg border border-gray-100 mb-6">
            <h1 class="text-3xl font-black text-orange-600 mb-6 flex items-center">
                <span class="mr-2">📊</span> 蝦皮建議售價對照計算機
            </h1>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div>
                    <label class="block text-sm font-bold text-gray-700 mb-2">商品進價成本 (未稅)</label>
                    <div class="relative">
                        <span class="absolute left-3 top-2 text-gray-400">$</span>
                        <input type="number" id="cost" value="500" class="pl-8 w-full px-4 py-2 bg-gray-50 border border-gray-200 rounded-lg focus:ring-2 focus:ring-orange-500 outline-none">
                    </div>
                </div>
                <div>
                    <label class="block text-sm font-bold text-gray-700 mb-2">最低下單數量 (MOQ)</label>
                    <input type="number" id="moq" value="1" min="1" class="w-full px-4 py-2 bg-gray-50 border border-gray-200 rounded-lg focus:ring-2 focus:ring-orange-500 outline-none">
                </div>
                <div>
                    <label class="block text-sm font-bold text-gray-700 mb-2">預期收入 (成本的 %)</label>
                    <div class="relative">
                        <input type="number" id="profitMargin" value="130" class="w-full px-4 py-2 bg-gray-50 border border-gray-200 rounded-lg focus:ring-2 focus:ring-orange-500 outline-none">
                        <span class="absolute right-3 top-2 text-gray-400">%</span>
                    </div>
                    <p class="text-xs text-gray-400 mt-1">100% 為拿回成本，130% 為賺 30%</p>
                </div>
            </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="card bg-white p-6 shadow-md border-t-4 border-blue-400">
                <div class="flex justify-between items-center mb-4">
                    <span class="px-3 py-1 bg-blue-100 text-blue-700 rounded-full text-xs font-bold">一般日模式</span>
                    <span class="text-gray-400 text-xs">手續費合計 8.5%</span>
                </div>
                <div class="text-center py-6">
                    <div class="text-gray-500 text-sm mb-1">單件建議售價</div>
                    <div class="text-5xl font-black text-blue-600">$<span id="price_normal">0</span></div>
                </div>
                <div class="space-y-3 border-t pt-4 text-sm text-gray-600" id="detail_normal">
                    </div>
            </div>

            <div class="card bg-white p-6 shadow-md border-t-4 border-orange-500">
                <div class="flex justify-between items-center mb-4">
                    <span class="px-3 py-1 bg-orange-100 text-orange-700 rounded-full text-xs font-bold">活動日模式</span>
                    <span class="text-gray-400 text-xs">手續費合計 12%</span>
                </div>
                <div class="text-center py-6">
                    <div class="text-gray-500 text-sm mb-1">單件建議售價</div>
                    <div class="text-5xl font-black text-orange-600">$<span id="price_campaign">0</span></div>
                </div>
                <div class="space-y-3 border-t pt-4 text-sm text-gray-600" id="detail_campaign">
                    </div>
            </div>
        </div>

        <div class="mt-8 bg-gray-100 p-4 rounded-lg text-xs text-gray-500 leading-relaxed">
            <p>💡 <b>計算邏輯備註：</b></p>
            <p>1. 本計算器採逆推法：售價 = (成本×數量×利潤率 + 免運費 + 發票固定成本) ÷ (數量 × (1 - 抽成率))。</p>
            <p>2. 蝦皮代開發票成本依您提供之公式：(進價×5%) + 2.5 元計算。</p>
            <p>3. 建議售價已自動「無條件進位」至整數，確保利潤不被稀釋。</p>
        </div>
    </div>

    <script>
        const inputs = ['cost', 'moq', 'profitMargin'];

        function getCalculatedData(isCampaign) {
            const cost = parseFloat(document.getElementById('cost').value) || 0;
            const moq = parseInt(document.getElementById('moq').value) || 1;
            const targetMargin = parseFloat(document.getElementById('profitMargin').value) / 100 || 1;

            // 費率設定
            const transFeeRate = isCampaign ? 0.08 : 0.06;
            const payFeeRate = 0.025;
            const coinsFeeRate = isCampaign ? 0.015 : 0;
            const freeShipFee = 60;
            const invoiceCost = (cost * 0.05) + 2.5;

            // 總抽成比率
            const totalFeeRate = transFeeRate + payFeeRate + coinsFeeRate;
            
            // 逆推公式
            const totalTargetIncome = (cost * moq * targetMargin) + freeShipFee + invoiceCost;
            const suggestedPrice = Math.ceil(totalTargetIncome / (moq * (1 - totalFeeRate)));
            
            const totalRevenue = suggestedPrice * moq;
            
            return {
                price: suggestedPrice,
                fees: {
                    trans: Math.round(totalRevenue * transFeeRate),
                    pay: Math.round(totalRevenue * payFeeRate),
                    coins: Math.round(totalRevenue * coinsFeeRate),
                    ship: freeShipFee,
                    invoice: invoiceCost.toFixed(1)
                },
                rates: {
                    trans: transFeeRate * 100,
                    pay: payFeeRate * 100,
                    coins: coinsFeeRate * 100
                }
            };
        }

        function updateUI() {
            const normal = getCalculatedData(false);
            const campaign = getCalculatedData(true);

            // 更新售價
            document.getElementById('price_normal').innerText = normal.price.toLocaleString();
            document.getElementById('price_campaign').innerText = campaign.price.toLocaleString();

            // 更新明細 - 一般日
            document.getElementById('detail_normal').innerHTML = `
                <div class="flex justify-between"><span>成交手續費 (${normal.rates.trans}%)</span><span class="font-medium text-red-500">-$${normal.fees.trans}</span></div>
                <div class="flex justify-between"><span>金流處理費 (${normal.rates.pay}%)</span><span class="font-medium text-red-500">-$${normal.fees.pay}</span></div>
                <div class="flex justify-between"><span>免運手續費</span><span class="font-medium text-red-500">-$${normal.fees.ship}</span></div>
                <div class="flex justify-between"><span>蝦皮代開發票成本</span><span class="font-medium text-red-500">-$${normal.fees.invoice}</span></div>
                <div class="flex justify-between border-t pt-2 font-bold text-gray-800"><span>預估單筆淨收入</span><span>$${Math.floor(normal.price * parseInt(document.getElementById('moq').value) - (normal.fees.trans + normal.fees.pay + normal.fees.ship + parseFloat(normal.fees.invoice)))}</span></div>
            `;

            // 更新明細 - 活動日
            document.getElementById('detail_campaign').innerHTML = `
                <div class="flex justify-between"><span>成交手續費 (${campaign.rates.trans}%)</span><span class="font-medium text-red-500">-$${campaign.fees.trans}</span></div>
                <div class="flex justify-between"><span>金流處理費 (${campaign.rates.pay}%)</span><span class="font-medium text-red-500">-$${campaign.fees.pay}</span></div>
                <div class="flex justify-between"><span>5% 蝦幣回饋 (${campaign.rates.coins}%)</span><span class="font-medium text-red-500">-$${campaign.fees.coins}</span></div>
                <div class="flex justify-between"><span>免運手續費</span><span class="font-medium text-red-500">-$${campaign.fees.ship}</span></div>
                <div class="flex justify-between"><span>蝦皮代開發票成本</span><span class="font-medium text-red-500">-$${campaign.fees.invoice}</span></div>
                <div class="flex justify-between border-t pt-2 font-bold text-gray-800"><span>預估單筆淨收入</span><span>$${Math.floor(campaign.price * parseInt(document.getElementById('moq').value) - (campaign.fees.trans + campaign.fees.pay + campaign.fees.coins + campaign.fees.ship + parseFloat(campaign.fees.invoice)))}</span></div>
            `;
        }

        inputs.forEach(id => document.getElementById(id).addEventListener('input', updateUI));
        updateUI();
    </script>
</body>
</html>
