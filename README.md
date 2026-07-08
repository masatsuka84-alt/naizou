[2026年度解剖学（内臓総論）テスト対策.html](https://github.com/user-attachments/files/29786307/2026.html)
# naizou<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>解剖学（内臓）高機能クイズアプリ</title>
    <style>
        body {
            font-family: 'Helvetica Neue', Arial, sans-serif;
            background-color: #f4f7f6;
            color: #333;
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
        }
        .quiz-container {
            background-color: #fff;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            width: 100%;
            max-width: 800px;
            padding: 30px;
            box-sizing: border-box;
        }
        h1 {
            font-size: 24px;
            color: #2c3e50;
            border-bottom: 2px solid #3498db;
            padding-bottom: 10px;
            margin-top: 0;
            text-align: center;
        }
        h2 {
            font-size: 16px;
            color: #34495e;
            margin-top: 20px;
            margin-bottom: 10px;
            text-align: left;
        }
        .meta-info {
            display: flex;
            justify-content: space-between;
            font-weight: bold;
            color: #7f8c8d;
            margin-bottom: 10px;
        }
        .progress-container {
            width: 100%;
            background-color: #e2e8f0;
            border-radius: 10px;
            height: 12px;
            margin-bottom: 25px;
            overflow: hidden;
        }
        .progress-bar {
            height: 100%;
            background-color: #2ecc71;
            width: 0%;
            transition: width 0.3s ease;
        }
        .question-text {
            font-size: 18px;
            line-height: 1.6;
            margin-bottom: 25px;
            background-color: #f8f9fa;
            padding: 15px;
            border-left: 5px solid #3498db;
            border-radius: 4px;
        }
        .options-container {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }
        .option-btn {
            background-color: #fff;
            border: 2px solid #bdc3c7;
            border-radius: 6px;
            padding: 15px 20px;
            font-size: 16px;
            text-align: left;
            cursor: pointer;
            transition: all 0.2s ease;
        }
        .option-btn:hover {
            background-color: #f0f3f4;
            border-color: #7f8c8d;
        }
        .menu-screen {
            text-align: center;
        }
        .checkbox-group, .radio-group {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
            gap: 15px;
            margin: 10px 0 25px 0;
            text-align: left;
            padding: 15px;
            background: #f8f9fa;
            border-radius: 6px;
        }
        .checkbox-label, .radio-label {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 16px;
            cursor: pointer;
        }
        .checkbox-label input, .radio-label input {
            width: 18px;
            height: 18px;
        }
        .result-screen {
            text-align: center;
            padding: 20px 0;
        }
        .score {
            font-size: 48px;
            color: #e74c3c;
            font-weight: bold;
            margin: 15px 0;
        }
        .action-btn {
            background-color: #3498db;
            color: white;
            border: none;
            border-radius: 4px;
            padding: 12px 30px;
            font-size: 18px;
            cursor: pointer;
            margin: 10px 5px;
        }
        .action-btn:hover {
            background-color: #2980b9;
        }
        .action-btn.secondary {
            background-color: #95a5a6;
        }
        .action-btn.secondary:hover {
            background-color: #7f8c8d;
        }
        .feedback {
            font-size: 20px;
            font-weight: bold;
            margin-top: 20px;
            padding: 10px;
            border-radius: 4px;
            text-align: center;
        }
        .correct { background-color: #d4edda; color: #155724; }
        .incorrect { background-color: #f8d7da; color: #721c24; }
        
        .illustration-container {
            margin: 20px auto;
            width: 150px;
            height: 150px;
            display: flex;
            justify-content: center;
            align-items: center;
        }
    </style>
</head>
<body>

<div class="quiz-container" id="quiz-app">
</div>

<script>
const masterQuizData = [
    // 内臓総論
    { category: "内臓総論", text: "解剖学で内臓として扱う器官は消化・呼吸器系、泌尿生殖器系、内分泌系である。一方、心臓と脾臓は〔 ❓ 〕系である。", options: ["循環器", "神経", "感覚器", "運動器", "外皮"], answer: "循環器" },
    { category: "内臓総論", text: "脳は〔 ❓ 〕系である。", options: ["神経", "循環器", "感覚器", "内分泌", "生殖"], answer: "神経" },
    { category: "内臓総論", text: "眼球は〔 ❓ 〕系である。", options: ["感覚器", "神経", "循環器", "呼吸器", "泌尿"], answer: "感覚器" },
    { category: "内臓総論", text: "内臓は内部が中空になっている〔 ❓ 〕器官と、実質細胞が充実している実質器官に分けられる。", options: ["中空（管状）", "運動", "中枢", "末梢", "感覚"], answer: "中空（管状）" },
    { category: "内臓総論", text: "消化管、気道、尿路、精路等は〔 ❓ 〕器官である。", options: ["中空（管状）", "実質", "感覚", "内分泌", "免疫"], answer: "中空（管状）" },
    { category: "内臓総論", text: "消化腺、肺、腎臓、精巣などは〔 ❓ 〕器官である。", options: ["実質", "中空（管状）", "膜性", "線維性", "筋性"], answer: "実質" },
    { category: "内臓総論", text: "中空臓器は筋層を挟んで、内層に〔 ❓ 〕がある。", options: ["粘膜", "漿膜", "外膜", "筋膜", "皮下組織"], answer: "粘膜" },
    { category: "内臓総論", text: "中空臓器の外層には〔 ❓ 〕か漿膜がある。", options: ["外膜", "粘膜", "筋層", "粘膜下層", "内皮"], answer: "外膜" },
    { category: "内臓総論", text: "中空臓器の外層には外膜か〔 ❓ 〕がある。", options: ["漿膜", "粘膜", "粘膜下層", "固有層", "外皮"], answer: "漿膜" },
    { category: "内臓総論", text: "外界に通じる中空臓器の内表面を覆う膜は、〔 ❓ 〕で構成される。", options: ["粘膜", "漿膜", "外膜", "滑膜", "皮膚"], answer: "粘膜" },
    { category: "内臓総論", text: "中空臓器の粘膜上皮は、口腔や咽頭壁、一部の食道壁等は〔 ❓ 〕を分泌する。", options: ["粘液", "漿液", "胃液", "唾液", "ホルモン"], answer: "粘液" },
    { category: "内臓総論", text: "中空臓器の筋層は通常走行の異なる〔 ❓ 〕で構成される。", options: ["平滑筋", "横紋筋", "骨格筋", "心筋", "線維組織"], answer: "平滑筋" },
    { category: "内臓総論", text: "口腔や咽頭壁、一部の食道壁等の筋層は〔 ❓ 〕で構成される。", options: ["横紋筋（骨格筋）", "平滑筋", "心筋", "不随意筋", "膠原線維"], answer: "横紋筋（骨格筋）" },
    { category: "内臓総論", text: "運動性ある臓器の外表面を被う膜は〔 ❓ 〕と呼ばれ、その表面から漿液を分泌する。", options: ["漿膜", "粘膜", "外膜", "筋膜", "胸膜"], answer: "漿膜" },
    { category: "内臓総論", text: "運動性ある臓器の外表面を被う漿膜からは、その表面から〔 ❓ 〕を分泌する。", options: ["漿液", "粘液", "組織液", "リンパ液", "血液"], answer: "漿液" },
    { category: "内臓総論", text: "漿膜は内臓表面を直接包む〔 ❓ 〕と体腔内壁に接着する壁側漿膜から成る。", options: ["臓側漿膜", "壁側漿膜", "腹膜", "胸膜", "粘膜固有層"], answer: "臓側漿膜" },
    { category: "内臓総論", text: "漿膜は内臓表面を直接包む臓側漿膜と、体腔内壁に接着する〔 ❓ 〕から成る。", options: ["壁側漿膜", "臓側漿膜", "粘膜下層", "外膜", "縦隔"], answer: "壁側漿膜" },
    { category: "内臓総論", text: "臓側漿膜と壁側漿膜の間の空隙を〔 ❓ 〕と呼ぶ。", options: ["漿膜腔", "関節腔", "硬膜外腔", "細胞間隙", "消化管腔"], answer: "漿膜腔" },
    { category: "内臓総論", text: "粘膜は〔 ❓ 〕、粘膜固有層、粘膜下層の3層に分けられる。", options: ["粘膜上皮", "粘膜筋板", "漿膜下組織", "内皮", "外膜"], answer: "粘膜上皮" },
    { category: "内臓総論", text: "胃以下の消化管では、粘膜固有層と粘膜下層の間に〔 ❓ 〕と呼ぶ平滑筋層がある。", options: ["粘膜筋板", "内斜索", "中輪層", "外縦層", "括約筋"], answer: "粘膜筋板" },
    { category: "内臓総論", text: "粘膜上皮は、機械的刺激の働く消化管初部と終部は〔 ❓ 〕上皮である。", options: ["重層扁平", "単層円柱", "多列繊毛", "単層扁平", "移行"], answer: "重層扁平" },
    { category: "内臓総論", text: "胃腸など吸収作用が行われる部位では〔 ❓ 〕上皮である。", options: ["単層円柱", "重層扁平", "多列繊毛", "単層立方", "移行"], answer: "単層円柱" },
    { category: "内臓総論", text: "気道や精路、卵管など輸送が行われる部位では〔 ❓ 〕上皮となる。", options: ["多列繊毛（繊毛）", "重層扁平", "単層円柱", "単層扁平", "移行"], answer: "多列繊毛（繊毛）" },
    { category: "内臓総論", text: "実質臓器は被膜から結合組織が入り込み実質を機能単位の小葉に分ける。これを〔 ❓ 〕という。", options: ["小葉間結合組織", "小葉内結合組織", "線維被膜", "実質細胞索", "小葉間中隔"], answer: "小葉間結合組織" },

    // 口腔
    { category: "口腔", text: "口腔は上唇、下唇及び頬に囲まれ、上唇・下唇と歯列弓の間を〔 ❓ 〕と呼ぶ。", options: ["口唇（口腔）前庭", "固有口腔", "口門", "咽頭", "頬棚"], answer: "口唇（口腔）前庭" },
    { category: "口腔", text: "上唇と下唇が合わさる両端は〔 ❓ 〕である。", options: ["口角", "唇紅縁", "人中", "口唇結節", "頬粘膜"], answer: "口角" },
    { category: "口腔", text: "口腔は上・下の歯列弓により前方の〔 ❓ 〕、後方の固有口腔に分けられる。", options: ["口腔前庭", "固有口腔", "口門", "咽頭", "頬棚"], answer: "口腔前庭" },
    { category: "口腔", text: "口腔は上・下の歯列弓により前方の口腔前庭、後方の〔 ❓ 〕に分けられる。", options: ["固有口腔", "口腔前庭", "咽頭", "口門", "硬口蓋"], answer: "固有口腔" },
    { category: "口腔", text: "口腔の後方は狭い〔 ❓ 〕を介して咽頭に連なる。", options: ["口（いん）門", "固有口腔", "口腔前庭", "咽頭狭部", "梨状陥凹"], answer: "口（いん）門" },
    { category: "口腔", text: "口腔の後方は狭い口門を介して〔 ❓ 〕に連なる。", options: ["咽頭", "喉頭", "食道", "気管", "鼻腔"], answer: "咽頭" },
    { category: "口腔", text: "口腔の上壁は鼻腔との境をする〔 ❓ 〕で、下壁は口腔底と呼ばれる。", options: ["口蓋", "頬", "舌根", "歯肉", "扁桃"], answer: "口蓋" },
    { category: "口腔", text: "軟口蓋は骨性口蓋の後ろにあり、中央の〔 ❓ 〕から2状のヒダが伸びる。", options: ["口蓋垂", "口蓋扁桃", "口蓋舌弓", "口蓋咽頭弓", "切歯乳頭"], answer: "口蓋垂" },
    { category: "口腔", text: "軟口蓋の中央から伸びる2状のヒダの間に〔 ❓ 〕が見られる。", options: ["口蓋扁桃", "咽頭扁桃", "舌扁桃", "耳管扁桃", "舌下腺"], answer: "口蓋扁桃" },
    { category: "口腔", text: "舌は口腔内にある筋性臓器で、舌背粘膜には多数の小突起〔 ❓ 〕が見られる。", options: ["舌乳頭", "味蕾", "舌小帯", "分界溝", "舌盲孔"], answer: "舌乳頭" },
    { category: "口腔", text: "舌乳頭には角質化して白っぽい〔 ❓ 〕乳頭がある。", options: ["糸状", "茸状", "葉状", "有郭", "円錐"], answer: "糸状" },
    { category: "口腔", text: "散在性で毛細血管のため赤く見えるのは〔 ❓ 〕乳頭である。", options: ["茸状", "糸状", "葉状", "有郭", "輪郭"], answer: "茸状" },
    { category: "口腔", text: "舌外側縁にみられるのは〔 ❓ 〕乳頭である。", options: ["葉状", "糸状", "茸状", "有郭", "分界"], answer: "葉状" },
    { category: "口腔", text: "舌体と舌根を分ける分界溝の前にあるのは〔 ❓ 〕乳頭である。", options: ["有郭", "糸状", "茸状", "葉状", "円錐"], answer: "有郭" },
    { category: "口腔", text: "両側の口蓋扁桃、耳管扁桃、舌根部の舌扁桃、咽頭壁の咽頭扁桃は〔 ❓ 〕と総称される。", options: ["ワルダイエルリンパ輪（扁桃輪）", "内臓リンパ網", "咽頭神経叢", "頚部扁桃組織", "口腔リンパ索"], answer: "ワルダイエルリンパ輪（扁桃輪）" },

    // 歯
    { category: "歯", text: "歯は粘膜で覆われた上・下顎骨の〔 ❓ 〕突起内にはまりこむ。", options: ["歯槽", "歯冠", "歯根", "茎状", "乳突"], answer: "歯槽" },
    { category: "歯", text: "歯の内、歯槽内に埋没した部位を〔 ❓ 〕という。", options: ["歯根", "歯冠", "歯頚", "象牙質", "セメント質"], answer: "歯根" },
    { category: "歯", text: "歯肉に囲まれた部位を歯頚、外部に現れた部位を〔 ❓ 〕という。", options: ["歯冠", "歯根", "エナメル質", "歯髄", "歯槽"], answer: "歯冠" },
    { category: "歯", text: "歯の主体は象牙質で歯根部には〔 ❓ 〕がその表面を覆う。", options: ["セメント質", "エナメル質", "歯根膜", "歯肉", "骨組織"], answer: "セメント質" },
    { category: "歯", text: "歯冠部には〔 ❓ 〕がその表面を覆う。", options: ["エナメル質", "セメント質", "象牙質", "歯髄", "歯根膜"], answer: "エナメル質" },
    { category: "歯", text: "歯の内部には〔 ❓ 〕腔が見られ、歯の血管や神経が歯髄と共にある。", options: ["歯髄", "象牙", "歯根", "歯槽", "歯冠"], answer: "歯髄" },
    { category: "歯", text: "永久歯では〔 ❓ 〕、犬歯、小臼歯、大臼歯が計32本見られる。", options: ["切歯", "乳歯", "智歯", "大臼歯", "門歯"], answer: "切歯" },
    { category: "歯", text: "永久歯では切歯、〔 ❓ 〕、小臼歯、大臼歯が計32本見られる。", options: ["犬歯", "切歯", "小臼歯", "大臼歯", "親知らず"], answer: "犬歯" },
    { category: "歯", text: "乳歯では永久歯にある〔 ❓ 〕がない。", options: ["小臼歯", "切歯", "犬歯", "大臼歯", "智歯"], answer: "小臼歯" },
    { category: "歯", text: "乳歯は小臼歯がないので計〔 ❓ 〕本である。", options: ["20", "28", "32", "24", "16"], answer: "20" },

    // 口腔腺
    { category: "口腔腺", text: "口腔粘膜内には唇に〔 ❓ 〕腺がみられる。", options: ["唇", "頬", "口蓋", "舌", "耳下"], answer: "唇" },
    { category: "口腔腺", text: "口腔粘膜内には頬部に〔 ❓ 〕腺がみられる。", options: ["頬", "唇", "口蓋", "舌", "顎下"], answer: "頬" },
    { category: "口腔腺", text: "口腔粘膜外に発達した〔 ❓ 〕は、耳下腺、顎下腺、舌下腺の3種ある。", options: ["大唾液腺", "小唾液腺", "粘液腺", "漿液腺", "内分泌腺"], answer: "大唾液腺" },
    { category: "口腔腺", text: "耳下腺は耳介の前下方にあり、導管は頬粘膜を貫いて〔 ❓ 〕に開く。", options: ["耳下腺乳頭（上顎第2大臼歯対向面）", "舌下小丘", "舌下ひだ", "口門", "固有口腔底"], answer: "耳下腺乳頭（上顎第2大臼歯対向面）" },
    { category: "口腔腺", text: "耳下腺の分泌液は〔 ❓ 〕性唾液である。", options: ["漿液", "粘液", "混合", "脂肪", "漿液粘液混合"], answer: "漿液" },
    { category: "口腔腺", text: "耳下腺はまた〔 ❓ 〕ホルモンを内分泌する。", options: ["パロチン", "インスリン", "ガストリン", "セクレチン", "グルカゴン"], answer: "パロチン" },
    { category: "口腔腺", text: "顎下腺は〔 ❓ 〕三角内にあり、粘液と漿液の混合性唾液を分泌する。", options: ["顎下", "頚動脈", "顎動脈", "聴覚", "舌下"], answer: "顎下" },
    { category: "口腔腺", text: "顎下腺の導管は、舌小帯基部の両側にある〔 ❓ 〕に開口する。", options: ["舌下小丘", "舌下ひだ", "耳下腺乳頭", "盲孔", "口蓋垂"], answer: "舌下小丘" },
    { category: "口腔腺", text: "舌下腺は舌下部両側にあり、混合性唾液を分泌する。多数の小導管は〔 ❓ 〕に開く。", options: ["舌下ひだ（小舌下腺管）", "舌下小丘（大舌下腺管）", "耳下腺乳頭", "切歯乳頭", "口門"], answer: "舌下ひだ（小舌下腺管）" },
    { category: "口腔腺", text: "舌下腺の1本の主幹（大舌下腺管）は〔 ❓ 〕に開く。", options: ["舌下小丘（大舌下腺管）", "舌下ひだ（小舌下腺管）", "耳下腺乳頭", "切歯乳頭", "口角粘膜"], answer: "舌下小丘（大舌下腺管）" },

    // 咽頭、食道
    { category: "咽頭・食道", text: "〔 ❓ 〕は頭蓋骨底部から第6-7頚椎位までの筋性臓器である。", options: ["咽頭", "喉頭", "食道", "気管", "口腔"], answer: "咽頭" },
    { category: "咽頭・食道", text: "咽頭を構成する筋は、咽頭収縮筋および〔 ❓ 〕である。", options: ["咽頭挙筋", "喉頭筋", "茎突舌骨筋", "顎二腹筋", "舌骨舌筋"], answer: "咽頭挙筋" },
    { category: "咽頭・食道", text: "咽頭は口腔から続き、食道に至ると共に、鼻腔から〔 ❓ 〕に至る気道の一部である。", options: ["喉頭", "咽頭", "気管", "気管支", "肺"], answer: "喉頭" },
    { category: "咽頭・食道", text: "咽頭は鼻部、口部、喉頭部に分けられ、鼻部には鼓室との間に〔 ❓ 〕が通じている。", options: ["耳管", "鼻涙管", "内耳道", "外耳道", "咽頭鼓室管"], answer: "耳管" },
    { category: "咽頭・食道", text: "咽頭の上後壁粘膜にはリンパ組織が発達して〔 ❓ 〕と呼ばれワルダイエルの咽頭輪を作る。", options: ["咽頭扁桃", "口蓋扁桃", "舌扁桃", "耳管扁桃", "リンパ節"], answer: "咽頭扁桃" },
    { category: "咽頭・食道", text: "食塊嚥下の際には咽頭と喉頭は引き上げられて〔 ❓ 〕は舌根に近づき、食塊は喉頭腔に入り難くなる。", options: ["喉頭蓋", "声帯ひだ", "披裂軟骨", "甲状軟骨", "仮声帯"], answer: "喉頭蓋" },
    { category: "咽頭・食道", text: "食道は約25cm程 of 筋性臓器で3箇所の狭癖部を持つ。第1狭癖部は第〔 ❓ 〕頚椎の高さの食道初部である。", options: ["6", "4", "7", "5", "1"], answer: "6" },
    { category: "咽頭・食道", text: "食道の第2狭癖部は第〔 ❓ 〕胸椎の高さの気管分岐部である。", options: ["4（または5）", "1", "10", "12", "6"], answer: "4（または5）" },
    { category: "咽頭・食道", text: "食道の第3狭癖部は第〔 ❓ 〕胸椎の高さの横隔膜貫通部である。", options: ["10", "12", "8", "4", "5"], answer: "10" },
    { category: "咽頭・食道", text: "食道の筋層は、上1/3は〔 ❓ 〕である。", options: ["横紋筋", "平滑筋", "心筋", "内斜索筋", "中輪層筋"], answer: "横紋筋" },
    { category: "咽頭・食道", text: "食道の筋層は、下1/3は〔 ❓ 〕である。", options: ["平滑筋", "横紋筋", "骨格筋", "不随意横紋筋", "混合筋"], answer: "平滑筋" },
    { category: "咽頭・食道", text: "食道の筋層は、中1/3は両者の〔 ❓ 〕である。", options: ["混合", "分離", "腱組織", "平滑筋のみ", "横紋筋のみ"], answer: "混合" },
    { category: "咽頭・食道", text: "食道粘膜の上皮は摩擦に強い〔 ❓ 〕上皮である。", options: ["重層扁平", "単層円柱", "多列繊毛", "移行", "単層扁平"], answer: "重層扁平" },
    { category: "咽頭・食道", text: "食道壁の静脈は、一方は胃の静脈に、他方は〔 ❓ 〕系の静脈と交通する。", options: ["奇静脈（上大静脈）", "門脈", "下大静脈", "肝静脈", "腎静脈"], answer: "奇静脈（上大静脈）" },
    { category: "咽頭・食道", text: "食道壁の静脈は、〔 ❓ 〕系と体循環系のバイパス（門脈大循環吻合）となる。", options: ["門脈", "肺循環", "体循環", "リンパ", "奇静脈"], answer: "門脈" },

    // 胃
    { category: "胃", text: "横隔膜の食道裂孔を貫いた胃の初部を〔 ❓ 〕という。", options: ["噴門", "幽門", "胃底", "胃体", "十二指腸"], answer: "噴門" },
    { category: "胃", text: "十二指腸に続く胃の終部を〔 ❓ 〕という。", options: ["幽門", "噴門", "胃底", "胃体", "幽門前庭"], answer: "幽門" },
    { category: "胃", text: "胃は左上方に膨出する部位を〔 ❓ 〕と呼ぶ。", options: ["胃底", "胃体", "噴門部", "幽門部", "大彎"], answer: "胃底" },
    { category: "胃", text: "胃底に続く広い部位を〔 ❓ 〕と呼ぶ。", options: ["胃体", "胃底", "幽門部", "噴門部", "小彎"], answer: "胃体" },
    { category: "胃", text: "胃は前後に扁平な嚢状臓器で、右上方の小さな彎曲を〔 ❓ 〕と呼ぶ。", options: ["小彎", "大彎", "角切痕", "噴門切痕", "胃底"], answer: "小彎" },
    { category: "胃", text: "胃の左下方の大きな彎曲を〔 ❓ 〕と呼ぶ。", options: ["大彎", "小彎", "胃体", "胃底", "幽門"], answer: "大彎" },
    { category: "胃", text: "胃の粘膜上皮は〔 ❓ 〕で、粘膜内には多数 of 腺組織が見られる。", options: ["単層円柱上皮", "重層扁平上皮", "多列繊毛上皮", "単層立方上皮", "移行上皮"], answer: "単層円柱上皮" },
    { category: "胃", text: "胃の腺組織には幽門部に〔 ❓ 〕がある。", options: ["幽門腺", "噴門腺", "胃底腺", "唾液腺", "腸腺"], answer: "幽門腺" },
    { category: "胃", text: "胃の腺組織には噴門部に〔 ❓ 〕がある。", options: ["噴門腺", "幽門腺", "胃底腺", "十二指腸腺", "ペプシン腺"], answer: "噴門腺" },
    { category: "胃", text: "胃体や胃底には〔 ❓ 〕がある。", options: ["胃底腺", "幽門腺", "噴門腺", "大腸腺", "混合腺"], answer: "胃底腺" },
    { category: "胃", text: "胃底腺の主細胞はペプシンの前駆物質である〔 ❓ 〕を分泌する。", options: ["ペプシノーゲン", "塩酸", "粘液", "ガストリン", "内因子"], answer: "ペプシノーゲン" },
    { category: "胃", text: "ペプシノーゲンは壁細胞が分泌する〔 ❓ 〕で活性化してペプシンとなる。", options: ["塩酸（胃酸）", "粘液", "ペプシン", "内因子", "セクレチン"], answer: "塩酸（胃酸）" },
    { category: "胃", text: "胃底腺の副細胞は〔 ❓ 〕を分泌する。", options: ["粘液", "塩酸", "ペプシノーゲン", "ガストリン", "ホルモン"], answer: "粘液" },
    { category: "胃", text: "胃の筋層は内斜層、中輪層、外縦層の3層有り、〔 ❓ 〕は中輪層筋が肥厚したものである。", options: ["幽門括約筋", "噴門括約筋", "オッディ括約筋", "内肛門括約筋", "回盲括約筋"], answer: "幽門括約筋" },
    { category: "胃", text: "胃に分布する各動脈が吻合して、小彎側・大彎側にそれぞれ〔 ❓ 〕動脈を形成する。", options: ["動脈網（血管輪）", "終動脈", "奇網", "門脈網", "静脈叢"], answer: "動脈網（血管輪）" },

    // 小腸
    { category: "小腸", text: "小腸は胃の幽門から続き、大腸に連結する〔 ❓ 〕部までをいう。", options: ["回盲", "十二指腸", "空腸", "盲腸", "直腸"], answer: "回盲" },
    { category: "小腸", text: "小腸は、後腹壁に固定され腸間膜を持たない〔 ❓ 〕に分けられる。", options: ["十二指腸", "空腸", "回腸", "盲腸", "結腸"], answer: "十二指腸" },
    { category: "小腸", text: "小腸のうち、可動性のある腸間膜腸の前半約2/5を〔 ❓ 〕という。", options: ["空腸", "十二指腸", "回腸", "盲腸", "直腸"], answer: "空腸" },
    { category: "小腸", text: "腸間膜腸の後半約3/5を〔 ❓ 〕に分けられる。", options: ["回腸", "空腸", "十二指腸", "盲腸", "結腸"], answer: "回腸" },
    { category: "小腸", text: "十二指腸は約25cmの長さで、C字型で間に〔 ❓ 〕を挟む。", options: ["膵頭", "膵尾", "脾臓", "肝臓", "腎臓"], answer: "膵頭" },
    { category: "小腸", text: "十二指腸は上部、下行部、下部、上行部に区別されるが、総胆管は〔 ❓ 〕部の大十二指腸乳頭に開く。", options: ["下行", "上部", "下部", "上行", "水平"], answer: "下行" },
    { category: "小腸", text: "大十二指腸乳頭（ファーター乳頭）には〔 ❓ 〕の括約筋がある。", options: ["オッディ（十二指腸乳頭）", "幽門", "噴門", "回盲", "肛門"], answer: "オッディ（十二指腸乳頭）" },
    { category: "小腸", text: "十二指腸末端部は前方に向かって曲がり空腸に続く部位を〔 ❓ 〕曲という。", options: ["十二指腸空腸", "回盲", "結腸右", "結腸左", "胃体"], answer: "十二指腸空腸" },
    { category: "小腸", text: "十二指腸空腸曲には〔 ❓ 〕靭帯（平滑筋を含むヒダ）があって、空腸初部を後腹壁に固定する。", options: ["トライツ（十二指腸懸垂）", "肝十二指腸", "鎌状", "固有", "冠状"], answer: "トライツ（十二指腸懸垂）" },
    { category: "小腸", text: "十二指腸粘膜には輪状ヒダの他に下行部に〔 ❓ 〕ヒダが見られる。", options: ["縦走", "半月", "横行", "らせん", "放射状"], answer: "縦走" },
    { category: "小腸", text: "小腸の内、左上腹部を〔 ❓ 〕が占める。", options: ["空腸", "回腸", "十二指腸", "盲腸", "上行結腸"], answer: "空腸" },
    { category: "小腸", text: "小腸の内、右下腹部を〔 ❓ 〕が占める。", options: ["回腸", "空腸", "十二指腸", "下行結腸", "直腸"], answer: "回腸" },
    { category: "小腸", text: "回腸と大腸の移行部には〔 ❓ 〕が見られ、大腸内容物の逆流を防ぐ。", options: ["回盲弁（バウヒン弁）", "幽門弁", "オッディ括約筋", "肛門弁", "半月ひだ"], answer: "回盲弁（バウヒン弁）" },
    { category: "小腸", text: "小腸壁には吸収面積を増すために輪状ヒダの他に小突起〔 ❓ 〕をもつ。", options: ["腸絨毛", "微絨毛", "粘膜ひだ", "腸腺突起", "結腸膨起"], answer: "腸絨毛" },
    { category: "小腸", text: "空腸と回腸は漿膜が二重の腸間膜により後腹壁に固着している。約15-16cmのこの固定部を〔 ❓ 〕という。", options: ["腸間膜根", "十二指腸懸垂靭帯", "大網", "小網", "後腹壁筋膜"], answer: "腸間膜根" },

    // 大腸
    { category: "大腸", text: "大腸は小腸から続く部位で腹腔全周を囲む。部位により〔 ❓ 〕、結腸、直腸に分けられる。", options: ["盲腸", "十二指腸", "空腸", "回腸", "肛門管"], answer: "盲腸" },
    { category: "大腸", text: "大腸は部位により盲腸、結腸、〔 ❓ 〕に分けられる。", options: ["直腸", "回腸", "空腸", "十二指腸", "肛門"], answer: "直腸" },
    { category: "大腸", text: "盲腸は右下腹部で〔 ❓ 〕より下方の大腸をいう。", options: ["回盲弁", "幽門", "虫垂突起", "結腸ひも", "直腸横ひだ"], answer: "回盲弁" },
    { category: "大腸", text: "盲腸の内側壁からは数cmの〔 ❓ 〕が伸びている。", options: ["虫垂", "腸絨毛", "結腸ひも", "腹膜垂", "肛門柱"], answer: "虫垂" },
    { category: "大腸", text: "臍と右上前腸骨棘を結ぶ外側1/3の点を虫垂の体表投影点として〔 ❓ 〕点という。", options: ["マックバーニー（McBurney）", "ランツ", "ムニュッシー", "クッパー", "ハイスター"], answer: "マックバーニー（McBurney）" },
    { category: "大腸", text: "結腸は間膜のある〔 ❓ 〕結腸、乙状（S状）結腸に分けられる。", options: ["横行", "上行", "下行", "直", "盲"], answer: "横行" },
    { category: "大腸", text: "結腸は間膜のある横行結腸、〔 ❓ 〕結腸に分けられる。", options: ["乙状（S状）", "上行", "下行", "盲", "直"], answer: "乙状（S状）" },
    { category: "大腸", text: "結腸は間膜のない〔 ❓ 〕結腸、下行結腸に分けられる。", options: ["上行", "横行", "乙状", "S状", "直"], answer: "上行" },
    { category: "大腸", text: "結腸は間膜のない上行結腸、〔 ❓ 〕結腸に分けられる。", options: ["下行", "横行", "乙状", "S状", "直"], answer: "下行" },
    { category: "大腸", text: "大腸壁の縦走筋は3ヶ所で肥厚して3本の〔 ❓ 〕を形成する。", options: ["結腸ひも", "結腸膨起", "半月ひだ", "腹膜垂", "直腸横ひだ"], answer: "結腸ひも" },
    { category: "大腸", text: "結腸ひものの作用により大腸はくびれ、外方に〔 ❓ 〕が形成される。", options: ["結腸膨起", "半月ひだ", "腹膜垂", "肛門柱", "腸絨毛"], answer: "結腸膨起" },
    { category: "大腸", text: "結腸の内腔には、結腸ひもに対応して〔 ❓ 〕が形成される。", options: ["半月ひだ", "輪状ひだ", "縦走ひだ", "直腸横ひだ", "らせんひだ"], answer: "半月ひだ" },
    { category: "大腸", text: "直腸は骨盤腔内にあり骨盤底を貫いて〔 ❓ 〕として開放している。", options: ["肛門", "尿道", "回盲部", "肛門柱", "歯状線"], answer: "肛門" },
    { category: "大腸", text: "肛門管上方で直腸横ヒダの下方部は〔 ❓ 〕と呼ばれる縦走するヒダをなす。", options: ["肛門柱", "歯状線", "肛門弁", "肛門櫛", "白線"], answer: "肛門柱" },
    { category: "大腸", text: "肛門管下端には皮膚と粘膜の移行部に〔 ❓ 〕がある。", options: ["歯状線", "肛門柱", "肛門櫛", "白線", "外肛門括約筋"], answer: "歯状線" },
    { category: "大腸", text: "歯状線の周囲は直腸静脈叢が発達して〔 ❓ 〕の好発部位となる。", options: ["痔核（いぼ痔）", "ポリープ", "癌", "憩室", "潰瘍"], answer: "痔核（いぼ痔）" },
    { category: "大腸", text: "肛門は〔 ❓ 〕性の内肛門括約筋をもつ。", options: ["平滑筋（不随意筋）", "横紋筋（随意筋）", "骨格筋", "心筋", "筋膜組織"], answer: "平滑筋（不随意筋）" },
    { category: "大腸", text: "肛門は〔 ❓ 〕性の外肛門括約筋をもつ。", options: ["横紋筋（随意筋）", "平滑筋（不随意筋）", "内臓筋", "自律神経支配筋", "不随意筋"], answer: "横紋筋（随意筋）" },
    { category: "大腸", text: "大腸粘膜の上皮は〔 ❓ 〕上皮である。", options: ["単層円柱", "重層扁平", "移行", "多列繊毛", "単層扁平"], answer: "単層円柱" },
    { category: "大腸", text: "肛門粘膜の下部上皮は〔 ❓ 〕上皮である。", options: ["重層扁平", "単層円柱", "単層立方", "多列繊毛", "移行"], answer: "重層扁平" },

    // 肝臓
    { category: "肝臓", text: "肝臓は直径1-2mmの多面形の〔 ❓ 〕葉の集合体である。", options: ["肝小", "肝大", "尾状", "方形", "肝固有"], answer: "肝小" },
    { category: "肝臓", text: "肝小葉の中央には〔 ❓ 〕静脈が縦走し、その周囲に肝細胞索が放射状に配列する。", options: ["中心", "小葉間", "肝", "門", "下大"], answer: "中心" },
    { category: "肝臓", text: "肝細胞の間には〔 ❓ 〕が始まり、小葉間胆管を経て肝門に向かう。", options: ["毛細胆管", "小葉間胆管", "総肝管", "胆嚢管", "シヌソイド"], answer: "毛細胆管" },
    { category: "肝臓", text: "小葉間胆管を経て〔 ❓ 〕となって肝門に向かう。", options: ["肝管", "総胆管", "胆嚢管", "中心静脈", "肝静脈"], answer: "肝管" },
    { category: "肝臓", text: "肝外胆路には左右肝管→〔 ❓ 〕→総胆管→大十二指腸乳頭のコースをとる。", options: ["総肝管", "胆嚢管", "毛細胆管", "肝膵管膨大部", "肝管"], answer: "総肝管" },
    { category: "肝臓", text: "左右肝管から続くコースに、胆嚢からの〔 ❓ 〕が加わって総胆管となる。", options: ["胆嚢管", "総肝管", "肝管", "膵管", "副膵管"], answer: "胆嚢管" },
    { category: "肝臓", text: "肝門からは細い〔 ❓ 〕と太い門脈の血管が肝臓に入る。", options: ["固有肝動脈", "総肝動脈", "腹腔動脈", "肝静脈", "小葉間動脈"], answer: "固有肝動脈" },
    { category: "肝臓", text: "肝門からは細い固有肝動脈と、太い〔 ❓ 〕の血管が肝臓に入る。", options: ["門脈", "肝静脈", "下大静脈", "腹大動脈", "脾静脈"], answer: "門脈" },
    { category: "肝臓", text: "固有肝動脈と門脈の両血管は小葉間血管を経て、肝細胞索周囲に〔 ❓ 〕を形成する。", options: ["シヌソイド（洞様毛細血管）", "中心静脈", "毛細胆管", "奇網", "連続性毛細血管"], answer: "シヌソイド（洞様毛細血管）" },
    { category: "肝臓", text: "シヌソイド壁には〔 ❓ 〕細胞と呼ばれる食作用をもつ星細胞がある。", options: ["クッパー（Kupffer）", "ランゲルハンス", "主", "壁", "副"], answer: "クッパー（Kupffer）" },
    { category: "肝臓", text: "中心静脈に集まった血液は〔 ❓ 〕静脈を経て下大静脈に注ぐ。", options: ["肝", "門", "小葉間", "脾", "腎"], answer: "肝" },
    { category: "肝臓", text: "肝臓の栄養血管は〔 ❓ 〕である。", options: ["固有肝動脈", "門脈", "肝静脈", "下大静脈", "腹腔動脈"], answer: "固有肝動脈" },
    { category: "肝臓", text: "消化管からの血液を肝臓に導く〔 ❓ 〕は機能血管である。", options: ["門脈", "固有肝動脈", "肝静脈", "下大静脈", "腹大動脈"], answer: "門脈" },
    { category: "肝臓", text: "胆嚢底の位置は体表からは、右〔 ❓ 〕線と肋骨弓との交点である。", options: ["鎖骨中", "腋窩", "前正中", "胸骨", "肩甲"], answer: "鎖骨中" },
    { category: "肝臓", text: "胆嚢頚部から胆嚢管の粘膜ヒダは、特に〔 ❓ 〕ヒダと呼ばれる。", options: ["らせん（ハイスター）", "輪状", "縦走", "半月", "横行"], answer: "らせん（ハイスター）" },

    // 膵臓
    { category: "膵臓", text: "膵臓は第1-2腰椎位で脊柱前面を横切り後腹壁に接着する〔 ❓ 〕器官である。", options: ["後腹膜（腹膜後）", "腹膜内", "胸空内", "骨盤腔内", "皮下"], answer: "後腹膜（腹膜後）" },
    { category: "膵臓", text: "膵臓は膵頭、膵体、膵尾に分かれ、〔 ❓ 〕は十二指腸に囲まれる。", options: ["膵頭", "膵体", "膵尾", "膵頸", "鈎状突起"], answer: "膵頭" },
    { category: "膵臓", text: "膵臓の〔 ❓ 〕は脾臓に接する。", options: ["膵尾", "膵頭", "膵体", "膵頸", "体尾部"], answer: "膵尾" },
    { category: "膵臓", text: "膵臓は〔 ❓ 〕を十二指腸に外分泌する一方、ホルモンを内分泌する。", options: ["膵液", "胆汁", "胃液", "腸液", "インスリン"], answer: "膵液" },
    { category: "膵臓", text: "膵臓のホルモンを分泌する細胞の集団名を〔 ❓ 〕という。", options: ["ランゲルハンス島（膵島）", "肝小葉", "胃底腺", "クッパー細胞", "オッディ括約筋"], answer: "ランゲルハンス島（膵島）" }
];

let activeQuizList = [];    
let incorrectQuizList = []; 
let currentQuestionIndex = 0;
let score = 0;
let isAnswered = false;
let mode = "normal";        

const appContainer = document.getElementById('quiz-app');

function shuffleArray(array) {
    const shuffled = [...array];
    for (let i = shuffled.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
    }
    return shuffled;
}

const categories = [...new Set(masterQuizData.map(q => q.category))];

function renderMenu() {
    appContainer.innerHTML = `
        <div class="menu-screen">
            <h1>解剖学（内臓）クイズメニュー</h1>
            
            <h2>1. 挑戦する分野（カテゴリ）を選択肢してください</h2>
            <div style="text-align: left; padding: 10px 15px; background: #eef7f9; border-radius: 6px; margin-bottom: 10px;">
                <label class="radio-label" style="font-weight: bold; color: #2980b9;">
                    <input type="radio" name="category-mode" value="all" checked onclick="toggleCategorySelection(false)">
                    全分野からランダムに出題
                </label>
                <label class="radio-label" style="font-weight: bold; color: #2c3e50; margin-top: 8px;">
                    <input type="radio" name="category-mode" value="select" onclick="toggleCategorySelection(true)">
                    各分野を指定して出題（以下から選択）
                </label>
            </div>
            
            <div class="checkbox-group" id="category-checkboxes" style="opacity: 0.5; pointer-events: none;">
                ${categories.map(cat => `
                    <label class="checkbox-label">
                        <input type="checkbox" name="category-select" value="${cat}">
                        ${cat}
                    </label>
                `).join('')}
            </div>
            
            <h2>2. 出題問数を選択してください</h2>
            <div class="radio-group">
                <label class="radio-label">
                    <input type="radio" name="question-count" value="10" checked>
                    10問
                </label>
                <label class="radio-label">
                    <input type="radio" name="question-count" value="20">
                    20問
                </label>
                <label class="radio-label">
                    <input type="radio" name="question-count" value="all">
                    選択した分野の全問題
                </label>
            </div>
            
            <button class="action-btn" onclick="startQuiz()" style="margin-top: 15px;">クイズを開始する</button>
        </div>
    `;
}

function toggleCategorySelection(enable) {
    const container = document.getElementById('category-checkboxes');
    const checkboxes = document.querySelectorAll('input[name="category-select"]');
    if (enable) {
        container.style.opacity = "1";
        container.style.pointerEvents = "auto";
        checkboxes.forEach(cb => cb.checked = true); // デフォルトで全チェック
    } else {
        container.style.opacity = "0.5";
        container.style.pointerEvents = "none";
        checkboxes.forEach(cb => cb.checked = false);
    }
}

function startQuiz() {
    const categoryMode = document.querySelector('input[name="category-mode"]:checked').value;
    let baseQuestions = [];

    if (categoryMode === "all") {
        baseQuestions = [...masterQuizData];
    } else {
        const checkedBoxes = document.querySelectorAll('input[name="category-select"]:checked');
        const selectedCategories = Array.from(checkedBoxes).map(cb => cb.value);

        if (selectedCategories.length === 0) {
            alert("少なくとも1つの分野を選択してください。");
            return;
        }
        baseQuestions = masterQuizData.filter(q => selectedCategories.includes(q.category));
    }

    // 出題用に一旦配列をシャッフル
    let shuffledBase = shuffleArray(baseQuestions);

    // 出題数の決定
    const countMode = document.querySelector('input[name="question-count"]:checked').value;
    if (countMode === "10") {
        activeQuizList = shuffledBase.slice(0, Math.min(10, shuffledBase.length));
    } else if (countMode === "20") {
        activeQuizList = shuffledBase.slice(0, Math.min(20, shuffledBase.length));
    } else {
        activeQuizList = shuffledBase; // 全問題
    }

    currentQuestionIndex = 0;
    score = 0;
    incorrectQuizList = [];
    mode = "normal";

    renderQuiz();
}

function renderQuiz() {
    if (currentQuestionIndex < activeQuizList.length) {
        const q = activeQuizList[currentQuestionIndex];
        isAnswered = false;

        const shuffledOptions = shuffleArray(q.options);
        const progressPercent = Math.round((currentQuestionIndex / activeQuizList.length) * 100);

        appContainer.innerHTML = `
            <div class="meta-info">
                <span>カテゴリ: ${q.category} ${mode === "review" ? " [復習モード]" : ""}</span>
                <span>問題: ${currentQuestionIndex + 1} / ${activeQuizList.length}</span>
            </div>
            <div class="progress-container">
                <div class="progress-bar" style="width: ${progressPercent}%;"></div>
            </div>
            <div class="question-text">${q.text}</div>
            <div class="options-container">
                ${shuffledOptions.map((option, idx) => `
                    <button class="option-btn" onclick="checkAnswer('${option}', this)">
                        ${idx + 1}. ${option}
                    </button>
                `).join('')}
            </div>
            <div id="feedback-area"></div>
        `;
    } else {
        renderResult();
    }
}

function checkAnswer(selectedOption, targetBtn) {
    if (isAnswered) return;
    isAnswered = true;

    const q = activeQuizList[currentQuestionIndex];
    const feedbackArea = document.getElementById('feedback-area');
    
    const buttons = document.querySelectorAll('.option-btn');
    buttons.forEach(btn => btn.disabled = true);

    if (selectedOption === q.answer) {
        score++;
        targetBtn.style.backgroundColor = '#d4edda';
        targetBtn.style.borderColor = '#28a745';
        feedbackArea.innerHTML = `<div class="feedback correct">⭕ 正解！</div>`;
    } else {
        targetBtn.style.backgroundColor = '#f8d7da';
        targetBtn.style.borderColor = '#dc3545';
        
        if (!incorrectQuizList.includes(q)) {
            incorrectQuizList.push(q);
        }

        buttons.forEach(btn => {
            const btnTextWithoutNumber = btn.innerText.replace(/^\d+\.\s*/, '');
            if (btnTextWithoutNumber === q.answer) {
                btn.style.backgroundColor = '#d4edda';
                btn.style.borderColor = '#28a745';
            }
        });
        feedbackArea.innerHTML = `<div class="feedback incorrect">❌ 不正解（正解: ${q.answer}）</div>`;
    }

    setTimeout(() => {
        feedbackArea.innerHTML += `<button class="action-btn" onclick="nextQuestion()">次の問題へ</button>`;
    }, 300);
}

function nextQuestion() {
    currentQuestionIndex++;
    renderQuiz();
}

function getIllustration(status) {
    if (status === "good") {
        return `
        <svg width="120" height="120" viewBox="0 0 16 16" style="image-rendering:pixelated;">
            <path d="M2 2h1v1H2zM13 2h1v1h-1zM1 10h1v1H1zM14 10h1v1h-1zM7 1h2v1H7z" fill="#f1c40f"/>
            <path d="M4 3h8v1h2v2h1v5h-1v2h-2v1H4v-1H2v-2H1V6h1V4h2z" fill="#f1c40f"/>
            <path d="M4 4h8v1h1v1h1v4h-1v1h-1v1H4v-1H3v-1H2V6h1V5h1z" fill="#ffeaa7"/>
            <path d="M4 6h2v1H4zm6 0h2v1h-2z" fill="#2c3e50"/>
            <path d="M3 8h2v1H3zm8 0h2v1h-2z" fill="#ff7675"/>
            <path d="M6 9h4v1H6zm1 1h2v1H7z" fill="#e74c3c"/>
        </svg>`;
    } else if (status === "bad") {
        return `
        <svg width="120" height="120" viewBox="0 0 16 16" style="image-rendering:pixelated;">
            <path d="M12 1h1v1h-1zM14 1h1v1h-1zM13 2h2v1h-2zM11 3h2v1h-2z" fill="#e74c3c"/>
            <path d="M4 4h8v1h2v2h1v5h-1v2h-2v1H4v-1H2v-2H1V7h1V5h2z" fill="#c0392b"/>
            <path d="M4 5h8v1h1v1h1v4h-1v1h-1v1H4v-1H3v-1H2V7h1V6h1z" fill="#fab1a0"/>
            <path d="M4 7h2v1H4zm6 0h2v1h-2z" fill="#2c3e50"/>
            <path d="M3 6h2v1H3zm8 0h2v1h-2z" fill="#2c3e50"/>
            <path d="M6 10h4v1H6zM6 9h1v1H6zm3 0h1v1H9z" fill="#2c3e50"/>
        </svg>`;
    } else {
        return `
        <svg width="120" height="120" viewBox="0 0 16 16" style="image-rendering:pixelated;">
            <path d="M4 4h8v1h2v2h1v5h-1v2h-2v1H4v-1H2v-2H1V7h1V5h2z" fill="#7f8c8d"/>
            <path d="M4 5h8v1h1v1h1v4h-1v1h-1v1H4v-1H3v-1H2V7h1V6h1z" fill="#dfe6e9"/>
            <path d="M4 7h2v1H4zm6 0h2v1h-2z" fill="#2c3e50"/>
            <path d="M6 9h4v1H6z" fill="#2c3e50"/>
        </svg>`;
    }
}

function renderResult() {
    const percent = Math.round((score / activeQuizList.length) * 100);
    
    const progressContainer = document.querySelector('.progress-container');
    if(progressContainer) {
        document.querySelector('.progress-bar').style.width = '100%';
    }

    let illustrationStatus = "normal";
    let evaluationMessage = "";
    let messageColor = "#333";

    if (percent >= 80) {
        illustrationStatus = "good";
        evaluationMessage = "素晴らしい！実力がしっかり身についていますね。日頃の努力の成果です。この調子で国試まで突っ走りましょう！お疲れ様でした！";
        messageColor = "#2ecc71";
    } else if (percent <= 30) {
        illustrationStatus = "bad";
        evaluationMessage = "これでは合格ラインに届きません！もう一度、プリントの基本事項を最初から見直して、確実に覚えるまで猛特訓してください！";
        messageColor = "#e74c3c";
    } else {
        illustrationStatus = "normal";
        evaluationMessage = "まずまずの結果です。合格まであと一歩！間違えたセクションを中心に何度も解き直して知識を定着させましょう。";
        messageColor = "#f39c12";
    }

    let htmlContent = `
        <div class="result-screen">
            <h1>${mode === "review" ? "復習完了！" : "クイズ終了！"}</h1>
            
            <div class="illustration-container">
                ${getIllustration(illustrationStatus)}
            </div>
            
            <div class="score">${percent}%</div>
            <p style="font-weight: bold; color: ${messageColor}; padding: 0 15px; line-height: 1.6;">${evaluationMessage}</p>
            <p>正解数: ${score} / ${activeQuizList.length} 問</p>
    `;

    if (incorrectQuizList.length > 0) {
        htmlContent += `
            <p style="color:#e74c3c; font-weight:bold;">間違えた問題が ${incorrectQuizList.length} 問あります。</p>
            <button class="action-btn" onclick="startReviewMode()">❌ 間違えた問題だけを復習する</button>
        `;
    } else {
        htmlContent += `<p style="color:#2ecc71; font-weight:bold;">素晴らしい！間違えた問題はありません！</p>`;
    }

    htmlContent += `
            <br>
            <button class="action-btn secondary" onclick="renderMenu()">メニューに戻る</button>
        </div>
    `;

    appContainer.innerHTML = htmlContent;
}

function startReviewMode() {
    activeQuizList = shuffleArray(incorrectQuizList);
    incorrectQuizList = []; 
    
    currentQuestionIndex = 0;
    score = 0;
    mode = "review";

    renderQuiz();
}

renderMenu();
</script>

</body>
</html>
