NOAH GRAPHICS — AI Assistant የማስተካከያ ፓኬጅ

በዚህ ፎልደር ውስጥ ያሉት
- public/index.html       የህዝብ ድረ-ገጽ
- public/admin.html       የAdmin መቆጣጠሪያ ገጽ
- netlify/functions/ai.js የAI ደህንነቱ የተጠበቀ የአገልጋይ ኮድ
- netlify.toml            የNetlify ማዋቀሪያ

አስፈላጊ
Gemini API Key በHTML ውስጥ ወይም በAI ቻት ውስጥ አታስገባ።
በNetlify Environment Variables ውስጥ ብቻ መቀመጥ አለበት።

የNetlify ማዋቀር
1. የNetlify ድረ-ገጽህን Dashboard ክፈት።
2. Project configuration / Site configuration > Environment variables ግባ።
3. አዲስ Variable ጨምር፦
   Key: GEMINI_API_KEY
   Value: ከGoogle AI Studio የምታገኘው Gemini API Key
4. Save አድርግ።
5. ሙሉውን Project Folder በNetlify Build Deployment እንደገና Deploy አድርግ።

ማስታወሻ
- ZIP ፋይሉን መጀመሪያ Extract / Unzip አድርግ።
- public እና netlify ፎልደሮችን እንዲሁም netlify.toml በአንድ Project Folder ውስጥ አቆይ።
- አንድ HTML ፋይል ብቻ መጫን AI Function አያካትትም። Git-connected deploy ወይም Netlify CLI ይጠቀሙ፤ ሙሉ Project Folder እንዲገነባና Function እንዲDeploy ያስፈልጋል።
- API Key በጎብኚዎች Browser ውስጥ አይቀመጥም።
- የAI ሞዴሉ Gemini 2.5 Flash ነው።
