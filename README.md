<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Trắc nghiệm 49 Từ Vựng B2-C1: Talkshow Idol & Đời Sống</title>
    <style>
        * { box-sizing: border-box; }
        body { 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
            background-color: #f4f1f8; /* Nền tím khói nhạt */
            color: #333; 
            margin: 0; 
            padding: 20px; 
            font-size: 16px; 
        }
        .container { max-width: 95%; margin: 0 auto; } 
        h1 { text-align: center; color: #4a235a; font-size: 1.8em; margin-bottom: 20px; line-height: 1.4;}
        
        /* Bảng điểm ghim trên cùng */
        .score-banner {
            position: sticky;
            top: 10px;
            background: #6c3483; /* Tím đậm */
            color: #fff;
            padding: 15px;
            text-align: center;
            font-size: 1.2em;
            font-weight: bold;
            z-index: 100;
            border-radius: 10px;
            margin-bottom: 20px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }

        /* --- KHUNG CÂU HỎI --- */
        .question-card { 
            background: #fff; 
            border-radius: 12px; 
            padding: 15px; 
            margin-bottom: 15px; 
            box-shadow: 0 4px 8px rgba(0,0,0,0.08); 
            border-top: 5px solid #1abc9c; /* Viền Xanh Rêu Teal */
        }
        .q-header { 
            font-size: 1em; 
            color: #7f8c8d; 
            font-weight: bold; 
            margin-bottom: 10px; 
            text-transform: uppercase;
        }
        .q-word { 
            font-size: 2.5em; 
            font-weight: bold; 
            color: #4a235a; 
            margin-bottom: 15px; 
            text-align: center; 
        }
        
        /* Lưới đáp án */
        .options { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
        @media (max-width: 600px) { .options { grid-template-columns: 1fr; } }
        
        .opt-btn { 
            padding: 15px; font-size: 1.1em; border: 2px solid #d2b4de; 
            border-radius: 8px; background: #fff; cursor: pointer; 
            transition: 0.2s; text-align: center; font-weight: bold; color: #34495e;
        }
        .opt-btn:hover:not(:disabled) { border-color: #1abc9c; background: #e8f8f5; }
        .opt-btn:disabled { cursor: default; }
        .opt-btn.correct { background: #d4edda; border-color: #28a745; color: #155724; }
        .opt-btn.wrong { background: #f8d7da; border-color: #dc3545; color: #721c24; }
        
        /* --- KHUNG GIẢI THÍCH CHI TIẾT --- */
        .explanation { 
            margin-top: 15px; 
            padding: 15px; 
            border-radius: 8px; 
            background: #fdfefe; 
            border-left: 5px solid #e74c3c; 
            line-height: 1.6;
            animation: fadeIn 0.4s ease-in-out;
            box-shadow: inset 0 0 10px rgba(0,0,0,0.02);
        }

        .correct-ans { 
            color: #c0392b; 
            font-size: 1.3em; 
            display: block; 
            margin-bottom: 8px;
            font-weight: bold;
        }

        .explanation .meaning { 
            margin-bottom: 15px; 
            color: #2c3e50; 
            font-size: 1.15em; 
        }
        
        /* --- KHU VỰC VÍ DỤ --- */
        .example-box {
            background: #f4f6f7; 
            padding: 15px; 
            border-radius: 6px; 
            margin-bottom: 15px; 
            border-left: 4px solid #8e44ad;
        }
        .example-box .ex-header strong {
            font-size: 1.2em;
            color: #6c3483;
        }

        .example-box .kr-ex { 
            font-weight: bold; 
            font-size: 1.4em; 
            color: #1abc9c;
            margin-left: 8px; 
            display: block;
            margin-top: 5px;
            line-height: 1.5;
        }

        .example-box .vn-ex { 
            font-size: 1.15em; 
            color: #34495e; 
            margin-top: 12px;
            border-top: 1px dashed #bdc3c7;
            padding-top: 10px;
        }

        /* --- PHÂN TÍCH HÁN HÀN --- */
        .han-viet-box {
            display: block; 
            background: #eafaf1; 
            color: black; 
            padding: 12px; 
            border-radius: 5px; 
            font-size: 1.15em; 
            border: 1px solid #a3e4d7;
        }
        .han-viet-box span { 
            font-weight: bold; 
            color: #117a65; 
            font-size: 1.1em;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

<div class="container">
    <h1>Bài tập Trắc nghiệm: 49 Từ vựng B2-C1<br> Chủ đề: Talkshow Idol, Tâm lý & Đời sống</h1>
    <div class="score-banner" id="score-text">Điểm: 0 / 0 (Đã làm: 0/49)</div>
    <div id="quiz-container"></div>
</div>

<script>
const vocabList = [
    { kr: "두 발 규정", vn: "Quy định về đầu tóc (ở trường học)", detail: "Những nội quy quy định độ dài, màu sắc hoặc kiểu tóc của học sinh.", ex_kr: "저희 학교 두 발 규정이 좀 엄격했거든요.", ex_vn: "Quy định về đầu tóc của trường em khá là nghiêm khắc ạ.", han: "<span>두발</span> (Đầu phát: tóc trên đầu) + <span>규정</span> (Quy định)." },
    { kr: "반삭", vn: "Kiểu tóc húi cua, đầu đinh", detail: "Cắt tóc rất ngắn, sát da đầu nhưng chưa đến mức cạo trọc hoàn toàn.", ex_kr: "어쩔 수 없이 반삭을 해야 했어요.", ex_vn: "Không còn cách nào khác nên em đã phải cắt tóc húi cua.", han: "<span>반</span> (Bán: một nửa) + <span>삭</span> (Tước: cạo)." },
    { kr: "입장", vn: "Lập trường, vị trí, hoàn cảnh", detail: "Góc nhìn, quan điểm hoặc hoàn cảnh của một người khi đối mặt với một vấn đề.", ex_kr: "제 입장에서는 그게 최선이었습니다.", ex_vn: "Đứng trên lập trường của em thì đó là cách tốt nhất rồi.", han: "<span>입장</span> (Lập trường)." },
    { kr: "로컬리즘", vn: "Tính cục bộ địa phương (Localism)", detail: "Tính chất bảo vệ, ưu tiên người địa phương và bài xích người từ nơi khác đến.", ex_kr: "거기 가니까 로컬리즘 텃세가 있더라고요.", ex_vn: "Đến đó rồi mới thấy ở đó có tính địa phương và sự chèn ép.", han: "💬 <span>Từ ngoại lai (Localism).</span>" },
    { kr: "텃세", vn: "Sự chèn ép, tính bài ngoại", detail: "Hành động tỏ vẻ bề trên, ma cũ bắt nạt ma mới của những người sống lâu ở một nơi.", ex_kr: "로컬리즘 텃세가 있었구나.", ex_vn: "Thì ra là có tính địa phương và sự chèn ép nhỉ.", han: "🌱 <span>Từ thuần Hàn (터: nền/đất + 세: thế lực).</span>" },
    { kr: "소외감", vn: "Cảm giác bị cô lập, lạc lõng", detail: "Cảm thấy bản thân bị cho ra rìa, không thuộc về một tập thể nào đó.", ex_kr: "약간 나 혼자 느끼는 소외감 같은 거 있잖아요.", ex_vn: "Có chút gì đó giống như cảm giác lạc lõng mà chỉ mình em tự cảm nhận được ấy.", han: "<span>소외</span> (Sơ ngoại: xa lánh) + <span>감</span> (Cảm: cảm giác)." },
    { kr: "만족하다", vn: "Thỏa mãn, hài lòng", detail: "Cảm thấy đủ, không mong cầu gì thêm.", ex_kr: "저는 지금 제 모습에 아주 만족합니다.", ex_vn: "Em rất hài lòng với hình ảnh hiện tại của bản thân.", han: "<span>만족</span> (Mãn túc: đầy đủ) + <span>하다</span>." },
    { kr: "출연하다", vn: "Xuất hiện (đóng phim, show truyền hình)", detail: "Ra mắt trước công chúng thông qua một chương trình phát sóng.", ex_kr: "이 프로그램에 출연하게 되어서 영광입니다.", ex_vn: "Thật vinh dự khi được xuất hiện (tham gia) chương trình này.", han: "<span>출연</span> (Xuất diễn) + <span>하다</span>." },
    { kr: "이해시키다", vn: "Thuyết phục, làm cho ai đó hiểu", detail: "Giúp người khác hiểu rõ được vấn đề hay ý định của mình.", ex_kr: "부모님을 어떻게든 이해시키려고 노력했어요.", ex_vn: "Em đã cố gắng thuyết phục (làm cho hiểu) bố mẹ bằng mọi cách.", han: "<span>이해</span> (Lý giải) + <span>시키다</span> (Bảo/Làm cho)." },
    { kr: "화제성", vn: "Sức hút truyền thông, tính chủ đề", detail: "Mức độ thu hút sự chú ý, tạo dư luận và được bàn tán sôi nổi.", ex_kr: "그때는 좀 화제성이 필요했던 시기였어요.", ex_vn: "Đó là thời kỳ chúng em rất cần có sức hút truyền thông (tính chủ đề).", han: "<span>화제</span> (Thoại đề) + <span>성</span> (Tính)." },
    { kr: "돌파구", vn: "Lối thoát, giải pháp đột phá", detail: "Con đường, phương pháp để vượt qua tình trạng bế tắc.", ex_kr: "그게 저희만의 돌파구였죠.", ex_vn: "Đó chính là bước đột phá (lối thoát) của riêng chúng em.", han: "<span>돌파</span> (Đột phá) + <span>구</span> (Khẩu: cửa)." },
    { kr: "방출하다", vn: "Giải phóng, phát ra, tỏa ra", detail: "Thể hiện, giải tỏa năng lượng hoặc sức hút cá nhân ra bên ngoài.", ex_kr: "저의 매력을 어디에다가 방출은 하고 싶은데...", ex_vn: "Em muốn giải phóng (tỏa ra) sức hút của mình ở đâu đó...", han: "<span>방출</span> (Phóng xuất) + <span>하다</span>." },
    { kr: "적극적", vn: "Tích cực, chủ động", detail: "Thái độ hăng hái, chủ động trong hành động và suy nghĩ.", ex_kr: "모든 일에 항상 적극적으로 참여하려고 합니다.", ex_vn: "Em luôn cố gắng tham gia một cách tích cực vào mọi việc.", han: "<span>적극</span> (Tích cực) + <span>적</span> (Đích)." },
    { kr: "팬클럽", vn: "Câu lạc bộ người hâm mộ (Fan club)", detail: "Cộng đồng những người yêu mến một nghệ sĩ hay người nổi tiếng.", ex_kr: "저희 팬클럽 아미 여러분들께 정말 감사합니다.", ex_vn: "Thực sự rất cảm ơn các bạn ARMY trong fan club của chúng mình.", han: "💬 <span>Từ ngoại lai (Fan club).</span>" },
    { kr: "거리를 두다", vn: "Giữ khoảng cách", detail: "Tạo khoảng trống về không gian hoặc tình cảm với ai đó.", ex_kr: "그 사건 이후로 약간 거리를 두게 되었어요.", ex_vn: "Sau sự kiện đó, em đã giữ khoảng cách một chút.", han: "🌱 <span>거리 (Khoảng cách) + 두다 (Đặt/Để).</span>" },
    { kr: "선배", vn: "Tiền bối, đàn anh đàn chị", detail: "Người vào trường, vào nghề trước mình.", ex_kr: "선배님들이 좋은 길을 닦아주셨죠.", ex_vn: "Các tiền bối đã mở ra một con đường rất tốt cho chúng em.", han: "<span>선배</span> (Tiền bối)." },
    { kr: "모범적", vn: "Mang tính gương mẫu, chuẩn mực", detail: "Đúng đắn, tốt đẹp, xứng đáng làm gương cho người khác noi theo.", ex_kr: "저희 선배분들의 그런 모범적인 것들 있잖아요.", ex_vn: "Có những điều mang tính gương mẫu như thế từ các tiền bối của chúng em mà.", han: "<span>모범</span> (Mô phạm) + <span>적</span> (Đích)." },
    { kr: "스튜", vn: "Món hầm nhừ (Stew)", detail: "Món ăn phương Tây có thịt và rau củ được hầm chín mềm.", ex_kr: "고기 스튜를 먹었는데 정말 맛있었어요.", ex_vn: "Em đã ăn món thịt hầm và nó thực sự rất ngon.", han: "💬 <span>Từ ngoại lai (Stew).</span>" },
    { kr: "입맛", vn: "Khẩu vị, vị giác ăn uống", detail: "Sở thích hoặc cảm giác về mùi vị thức ăn.", ex_kr: "입맛에 맞으실지 모르겠네요.", ex_vn: "Không biết có hợp với khẩu vị của anh không nữa.", han: "🌱 <span>Từ thuần Hàn (입: miệng + 맛: vị).</span>" },
    { kr: "어우러지다", vn: "Hòa quyện, kết hợp hài hòa", detail: "Các yếu tố (hương vị, màu sắc, âm thanh) trộn lẫn vào nhau tạo nên sự hoàn hảo.", ex_kr: "재료들의 맛이 참 잘 어우러집니다.", ex_vn: "Hương vị của các nguyên liệu hòa quyện vào nhau rất tốt.", han: "🌱 <span>Từ thuần Hàn.</span>" },
    { kr: "고소하다", vn: "Có vị bùi, ngậy béo", detail: "Vị ngon thơm, béo ngậy đặc trưng của các loại hạt, dầu mè...", ex_kr: "진짜 고소하고 맛있어요.", ex_vn: "Thực sự rất bùi và ngon ạ.", han: "🌱 <span>Từ thuần Hàn.</span>" },
    { kr: "소힘줄", vn: "Gân bò (Suji)", detail: "Phần gân của con bò, khi hầm lên ăn rất dai giòn và ngọt.", ex_kr: "소힘줄이 들어가서 식감이 아주 좋아요.", ex_vn: "Vì có gân bò nên kết cấu khi nhai rất là ngon.", han: "🌱 <span>Từ thuần Hàn (소: bò + 힘줄: gân).</span>" },
    { kr: "탱탱하다", vn: "Căng mọng, săn chắc", detail: "Độ đàn hồi tốt, căng tròn (chỉ làn da, sợi mì hoặc kết cấu đồ ăn).", ex_kr: "식감이 되게 탱탱하네요.", ex_vn: "Cảm giác khi nhai thực sự rất căng mọng và săn chắc.", han: "🌱 <span>Từ thuần Hàn.</span>" },
    { kr: "시상식", vn: "Lễ trao giải", detail: "Sự kiện được tổ chức để trao giải thưởng vinh danh các cá nhân, tập thể xuất sắc.", ex_kr: "시상식 무대에 섰을 때 정말 감격스러웠어요.", ex_vn: "Khi đứng trên sân khấu lễ trao giải, em đã vô cùng xúc động.", han: "<span>시상</span> (Thi thưởng: trao giải) + <span>식</span> (Thức: buổi lễ)." },
    { kr: "페르소나", vn: "Bản ngã xã hội, vỏ bọc (Persona)", detail: "Hình tượng, nhân cách mà một nghệ sĩ hoặc một người xây dựng để thể hiện trước công chúng.", ex_kr: "그냥 하나의 페르소나를 만드는 거를 좋아하나 봐요.", ex_vn: "Có vẻ em rất thích tạo ra một vỏ bọc (nhân cách thể hiện) cho riêng mình.", han: "💬 <span>Từ ngoại lai (Persona).</span>" },
    { kr: "연출", vn: "Sự đạo diễn, dàn dựng", detail: "Chỉ đạo, sắp xếp các yếu tố trên sân khấu hoặc trong phim ảnh.", ex_kr: "이번 콘서트의 무대 연출이 정말 화려했습니다.", ex_vn: "Phần dàn dựng sân khấu của buổi hòa nhạc lần này thực sự rất hoành tráng.", han: "<span>연출</span> (Diễn xuất: đạo diễn/dàn dựng)." },
    { kr: "몰입하다", vn: "Đắm chìm, tập trung cao độ", detail: "Dồn toàn bộ tâm trí, chú ý vào một nhân vật hoặc một sự việc.", ex_kr: "몰입해서 한다는 거를 워낙 익숙해져 있기도 하고...", ex_vn: "Việc đắm chìm tập trung cao độ để thực hiện thì vốn dĩ em cũng đã khá quen rồi...", han: "<span>몰입</span> (Một nhập: chìm đắm) + <span>하다</span>." },
    { kr: "매듭", vn: "Nút thắt", detail: "Mối buộc của sợi dây, hoặc ranh giới/điểm kết thúc của một sự việc.", ex_kr: "이렇게 하면은 매듭이 된다라는 거를...", ex_vn: "Việc nếu làm thế này sẽ tạo thành một nút thắt...", han: "🌱 <span>Từ thuần Hàn.</span>" },
    { kr: "풀어지다", vn: "Bị cởi ra, được hóa giải", detail: "Nút thắt được tháo bỏ, hoặc tâm lý căng thẳng được thả lỏng.", ex_kr: "팬들을 보니 긴장이 다 풀어졌어요.", ex_vn: "Nhìn thấy các fan, mọi căng thẳng của em đã được hóa giải.", han: "🌱 <span>Từ thuần Hàn (풀다: tháo/cởi + 어지다).</span>" },
    { kr: "충실하다", vn: "Tận tụy, trung thành", detail: "Hết lòng, thực hiện đầy đủ và chính xác trách nhiệm của mình.", ex_kr: "매 순간 기본에 충실하려고 합니다.", ex_vn: "Mỗi khoảnh khắc em đều cố gắng tận tụy với những điều cơ bản nhất.", han: "<span>충실</span> (Trung thực: hết lòng) + <span>하다</span>." },
    { kr: "부담감", vn: "Cảm giác gánh nặng, áp lực tâm lý", detail: "Sự lo lắng, đè nén trong lòng vì trách nhiệm lớn.", ex_kr: "부담감도 컸지만 끝까지 해냈습니다.", ex_vn: "Dù cảm giác áp lực cũng rất lớn nhưng em đã hoàn thành đến cùng.", han: "<span>부담</span> (Phụ đảm: gánh vác) + <span>감</span> (Cảm)." },
    { kr: "임하다", vn: "Đối mặt, tham gia, đảm nhận", detail: "Bước vào một tình huống, đối diện với một nhiệm vụ với thái độ sẵn sàng.", ex_kr: "항상 최선을 다하는 자세로 임하겠습니다.", ex_vn: "Em sẽ luôn tham gia (đối mặt) với một thái độ nỗ lực hết mình.", han: "<span>임</span> (Lâm: đến/đối mặt) + <span>하다</span>." },
    { kr: "스트레스 받다", vn: "Bị áp lực, căng thẳng tinh thần", detail: "Cảm thấy mệt mỏi, quá tải về mặt tâm lý.", ex_kr: "스케줄이 많아서 스트레스 받을 때도 있죠.", ex_vn: "Vì lịch trình nhiều nên cũng có những lúc em bị áp lực căng thẳng chứ.", han: "💬 <span>Stress + 받다 (Nhận).</span>" },
    { kr: "엄격하다", vn: "Nghiêm khắc, khắt khe", detail: "Đòi hỏi cao, quy tắc chặt chẽ, không dễ dãi.", ex_kr: "저희 안무 선생님은 정말 엄격하십니다.", ex_vn: "Thầy dạy vũ đạo của chúng em thực sự rất nghiêm khắc.", han: "<span>엄격</span> (Nghiêm cách: khắt khe) + <span>하다</span>." },
    { kr: "체력", vn: "Thể lực, sức bền cơ thể", detail: "Sức mạnh vật lý và độ dẻo dai của cơ thể.", ex_kr: "요즘은 체력 관리에 신경을 쓰고 있어요.", ex_vn: "Dạo này em đang chú tâm vào việc quản lý thể lực.", han: "<span>체력</span> (Thể lực)." },
    { kr: "실감되다", vn: "Cảm nhận chân thực, thấy rõ ràng", detail: "Cảm thấy một điều gì đó là sự thật một cách sống động.", ex_kr: "이제야 제가 가수가 되었다는 게 좀 실감이 되네요.", ex_vn: "Đến bây giờ em mới cảm nhận chân thực được việc mình đã trở thành ca sĩ.", han: "<span>실감</span> (Thực cảm) + <span>되다</span>." },
    { kr: "아티스트", vn: "Nghệ sĩ biểu diễn (Artist)", detail: "Người hoạt động sáng tạo trong nghệ thuật, đặc biệt là âm nhạc.", ex_kr: "항상 발전하는 아티스트가 되고 싶습니다.", ex_vn: "Em muốn trở thành một nghệ sĩ luôn luôn phát triển.", han: "💬 <span>Từ ngoại lai (Artist).</span>" },
    { kr: "활약", vn: "Sự hoạt động năng nổ", detail: "Thể hiện xuất sắc, đóng vai trò quan trọng trong một hoạt động.", ex_kr: "앞으로의 활약을 많이 기대해 주세요.", ex_vn: "Xin hãy mong đợi nhiều vào sự hoạt động năng nổ sắp tới của em nhé.", han: "<span>활약</span> (Hoạt dược: hoạt động mạnh mẽ)." },
    { kr: "열정", vn: "Nhiệt huyết, đam mê cháy bỏng", detail: "Tình cảm mãnh liệt, sự cống hiến hết mình cho một việc gì đó.", ex_kr: "음악에 대한 제 열정은 식지 않았습니다.", ex_vn: "Nhiệt huyết của em dành cho âm nhạc vẫn chưa hề nguội lạnh.", han: "<span>열정</span> (Nhiệt tình)." },
    { kr: "열기", vn: "Hơi nóng, bầu không khí sôi nổi", detail: "Sự cuồng nhiệt, háo hức lan tỏa từ một đám đông hay sự kiện.", ex_kr: "콘서트 현장의 열기가 정말 대단했어요.", ex_vn: "Sức nóng của hiện trường concert thực sự rất đáng kinh ngạc.", han: "<span>열기</span> (Nhiệt khí)." },
    { kr: "소문내다", vn: "Đồn đại, truyền tai nhau", detail: "Nói cho nhiều người biết, làm lan truyền thông tin.", ex_kr: "저희 앨범 나왔다고 여기저기 소문내 주세요.", ex_vn: "Album của chúng em ra mắt rồi, mọi người hãy đồn đại (quảng bá) rộng rãi giúp nhé.", han: "<span>소문</span> (Sở văn: tin đồn) + <span>내다</span>." },
    { kr: "홍보하다", vn: "Quảng bá, tuyên truyền (PR)", detail: "Giới thiệu sản phẩm, tác phẩm rộng rãi đến công chúng.", ex_kr: "새 앨범을 홍보하러 나왔습니다.", ex_vn: "Em đến đây để quảng bá cho album mới ạ.", han: "<span>홍보</span> (Hoằng báo: báo rộng rãi) + <span>하다</span>." },
    { kr: "시초", vn: "Khởi nguồn, khởi điểm", detail: "Điểm bắt đầu sơ khai của một sự kiện hay hiện tượng.", ex_kr: "그게 바로 모든 일의 시초였죠.", ex_vn: "Đó chính là khởi điểm của mọi chuyện.", han: "<span>시초</span> (Thủy sơ: ban đầu)." },
    { kr: "관심도", vn: "Mức độ quan tâm, độ chú ý", detail: "Mức độ mà dư luận hoặc mọi người dành sự tập trung cho một sự việc.", ex_kr: "대중들의 관심도가 엄청 높았어요.", ex_vn: "Mức độ quan tâm của đại chúng đã cực kỳ cao.", han: "<span>관심</span> (Quan tâm) + <span>도</span> (Độ: mức độ)." },
    { kr: "투어", vn: "Chuyến lưu diễn (Tour)", detail: "Hành trình đi đến nhiều thành phố, quốc gia để biểu diễn.", ex_kr: "월드 투어를 돌 때 정말 많은 것을 배웠습니다.", ex_vn: "Khi đi lưu diễn thế giới, em thực sự đã học hỏi được rất nhiều điều.", han: "💬 <span>Từ ngoại lai (Tour).</span>" },
    { kr: "이동하다", vn: "Di chuyển, chuyển dịch", detail: "Thay đổi vị trí từ nơi này sang nơi khác.", ex_kr: "이제 다음 장소로 이동하겠습니다.", ex_vn: "Bây giờ chúng ta sẽ di chuyển đến địa điểm tiếp theo.", han: "<span>이동</span> (Di động) + <span>하다</span>." },
    { kr: "발향", vn: "Sự tỏa hương", detail: "Quá trình mùi hương phát tán ra môi trường xung quanh.", ex_kr: "이게 발향이 진짜 좋거든요.", ex_vn: "Cái này độ tỏa hương thực sự rất tốt đấy ạ.", han: "<span>발향</span> (Phát hương)." },
    { kr: "공시디", vn: "Đĩa CD trắng", detail: "Đĩa CD chưa được ghi dữ liệu, đĩa trống.", ex_kr: "이거 혹시 공시디 아니에요?", ex_vn: "Cái này không lẽ là đĩa CD trắng (trống) sao ạ?", han: "<span>공</span> (Không: trống rỗng) + <span>CD</span>." },
    { kr: "알맹이", vn: "Ruột, phần cốt lõi", detail: "Phần nhân bên trong (trong đoạn này chỉ chiếc đĩa CD thật nằm bên trong vỏ).", ex_kr: "나중에 제가 이거 알맹이 들고 오겠습니다.", ex_vn: "Lát nữa em sẽ mang cái ruột (chiếc đĩa thật) đến ạ.", han: "🌱 <span>Từ thuần Hàn.</span>" }
];

// Trộn mảng 49 từ
vocabList.sort(() => 0.5 - Math.random());

// Tạo cấu trúc câu hỏi
const quizData = vocabList.map((item, index) => {
    let pool = vocabList.filter((_, i) => i !== index);
    pool.sort(() => 0.5 - Math.random());
    let distractors = [pool[0].vn, pool[1].vn, pool[2].vn];
    
    let options = [...distractors, item.vn];
    options.sort(() => 0.5 - Math.random());
    
    return {
        kr: item.kr,
        options: options,
        correctIndex: options.indexOf(item.vn),
        answerText: item.vn,
        detail: item.detail,
        ex_kr: item.ex_kr,
        ex_vn: item.ex_vn,
        han: item.han
    };
});

let score = 0;
let answeredCount = 0;
const container = document.getElementById('quiz-container');

function renderQuiz() {
    let html = '';
    quizData.forEach((q, qIndex) => {
        html += `
        <div class="question-card" id="q-card-${qIndex}">
            <div class="q-header">Câu ${qIndex + 1} / 49</div>
            <div class="q-word">${q.kr}</div>
            <div class="options" id="opts-${qIndex}">
                ${q.options.map((opt, oIndex) => `
                    <button class="opt-btn" onclick="checkAns(${qIndex}, ${oIndex}, this)">${opt}</button>
                `).join('')}
            </div>
            
            <div class="explanation" id="exp-${qIndex}" style="display:none;">
                <strong class="correct-ans">✅ Đáp án đúng: ${q.answerText}</strong>
                <div class="meaning"><em>Giải nghĩa:</em> ${q.detail}</div>
                
                <div class="example-box">
                    <div class="ex-header">
                        📖 <strong>Ví dụ (Talkshow):</strong> 
                        <span class="kr-ex">"${q.ex_kr}"</span>
                    </div>
                    <div class="vn-ex">➔ ${q.ex_vn}</div>
                </div>

                <div class="han-viet-box">🔍 <strong>Phân tích:</strong> ${q.han}</div>
            </div>
        </div>
        `;
    });
    container.innerHTML = html;
}

function checkAns(qIndex, selectedIndex, btnElement) {
    const q = quizData[qIndex];
    const optionsDiv = document.getElementById(`opts-${qIndex}`);
    const buttons = optionsDiv.querySelectorAll('.opt-btn');
    
    buttons.forEach((btn, idx) => {
        btn.disabled = true;
        if (idx === q.correctIndex) {
            btn.classList.add('correct');
        } else if (idx === selectedIndex) {
            btn.classList.add('wrong');
        }
    });
    
    answeredCount++;
    if (selectedIndex === q.correctIndex) {
        score++;
    }
    
    document.getElementById('score-text').innerText = `Điểm: ${score} / ${answeredCount} (Đã làm: ${answeredCount}/49)`;
    document.getElementById(`exp-${qIndex}`).style.display = 'block';
}

window.onload = renderQuiz;
</script>

</body>
</html>
