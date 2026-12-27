# GOPAL AI - NEPSE Assistant (GitHub static copy)

Created by Gopal Bashyal, CEO & Co-Founder · Gtowan Pvt. Ltd.

यो Muse भित्रको private website को उस्तै देखिने static copy हो। एउटै हलुका file (`index.html`) मा चल्छ, कुनै build वा server चाहिँदैन।

## के उस्तै छ

- उही नाम र पहिचान: "GOPAL AI - NEPSE Assistant", "Created by Gopal Bashyal, CEO & Co-Founder", "Gtowan Pvt. Ltd."
- सफा dark design, थोरै text, mobile मा तलको tab bar
- Screen: Home, Market, Chart, News, Demo Trading, Tools, Learn — जे जहाँ छ त्यहीँ खुल्छ

## के साँच्चै चल्छ

- **Demo Trading** — fake Rs. 1,00,000, buy/sell, kitta हाल्दा kat-kut preview, holding, नाफा/घाटा, trade history; browser को localStorage मा save हुन्छ। असली order होइन।
- **Tools** — kat-kut calculator (broker slab + SEBON 0.015% + DP Rs. 25 + sell मा profit को 5% tax अनुमान), WACC / average cost, forex converter (rate आफैँ हाल्ने), Risk:Reward।
- **Market** — आफ्नो CSV (`symbol,name,ltp,change`) import गरेर search र pagination सहित list।
- **Chart** — आफ्नो OHLC CSV (`date,open,high,low,close`) वा paste गरेको data बाट candle chart; demo sample पनि छ, स्पष्ट रूपमा demo भनेर लेखिएको।
- **Learn** — kitta/kat-kut, demo, stop-loss, WACC, IPO र safety का छोटा पाठ।

## के चल्दैन (इमानदार सीमा)

- **Golu AI chat छैन** — Golu बॉसका लागि मात्र हो, त्यसैले यो copy मा Golu को option/button नै राखिएको छैन। अरूले market/news/chart/demo/tools मात्र हेर्छन्।
- **असली live data छैन** — browser बाट CORS ले चल्ने, key नलाग्ने verified free source जोडिएको छैन, त्यसैले fake price/news देखाइएको छैन; Market/News मा सफा "data load भएन" message आउँछ। Free data असली live होइन — trade अघि price TMS/MeroShare मा जाँच्नुहोस्।
- **असली account / message / role छैन** — GitHub Pages मा Muse को backend चल्दैन, त्यसैले profile, message, Moderator/Manager/Worker/Blue tick यहाँ उस्तै चल्दैन। Fake account/message बनाइएको छैन।
- **Passcode सुरक्षा छैन** — static page मा साँचो passcode सुरक्षा हुँदैन, त्यसैले नक्कली lock पनि राखिएको छैन।
- **Background refresh छैन** — page बन्द हुँदा data आफैँ update हुँदैन।
- **निजी data छैन** — कसैको निजी जानकारी, passcode वा API key code मा हालिएको छैन। पैसा लाग्ने कुरा पनि छैन।

## GitHub Pages बारे

Repo private हुँदा free GitHub Pages चल्दैन। Repo public गर्ने कि नगर्ने भन्ने निर्णय बॉस (owner) को हो — public गरेपछि मात्र यो copy website को रूपमा खुल्छ।

## चलाउने तरिका

`index.html` browser मा खोल्ने, वा कुनै static host मा राख्ने। अरू file चाहिँदैन।

## सावधानी

यो financial advice होइन। Demo को नाफा/घाटा असली होइन, kat-kut हिसाब अनुमान मात्र हो। TMS/MeroShare को password, PIN वा OTP कसैलाई नदिनुहोस् — यो page ले कहिल्यै माग्दैन।

## Upgrade (27 Dec 2026)
Premium hero/tiles, light/dark theme, Watchlist, Trade Plan & Diary, local alert note, Market screener (min/max change, gainers/losers sort) + heatmap, Chart MA20/RSI14/high-low, extra calculators: dividend, bonus/right, IPO amount, SIP, position size, break-even/recovery. अझै static, live data/Golu/account छैन, fake केही छैन।
