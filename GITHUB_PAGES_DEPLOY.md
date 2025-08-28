# 📚 GitHub Pages 배포 가이드

## 🚀 **단계별 배포 방법**

### **1. GitHub 저장소 생성**

1. [github.com](https://github.com)에 로그인
2. 우상단 "+" 버튼 클릭 → "New repository"
3. 저장소 설정:
   - **Repository name**: `investment-ai` (또는 원하는 이름)
   - **Description**: `AI 기반 투자 분석 시스템`
   - **Public** 선택 (GitHub Pages 무료 사용)
   - "Add a README file" 체크 해제 (이미 있음)
4. "Create repository" 클릭

### **2. 파일 업로드**

**방법 A: 웹 인터페이스 사용**
1. 생성된 저장소에서 "uploading an existing file" 클릭
2. 다음 파일들을 드래그 앤 드롭:
   ```
   index.html
   README.md
   .nojekyll
   ```
3. Commit message: `🚀 투자 분석 AI 시스템 초기 배포`
4. "Commit changes" 클릭

**방법 B: Git 명령어 사용**
```bash
git clone https://github.com/YOUR_USERNAME/investment-ai.git
cd investment-ai
# 파일들을 여기에 복사
git add .
git commit -m "🚀 투자 분석 AI 시스템 초기 배포"
git push origin main
```

### **3. GitHub Pages 활성화**

1. 저장소의 **Settings** 탭 클릭
2. 왼쪽 메뉴에서 **Pages** 클릭
3. **Source** 설정:
   - "Deploy from a branch" 선택
   - **Branch**: `main` (또는 `master`)
   - **Folder**: `/ (root)`
4. **Save** 클릭
5. 몇 분 후 녹색 체크와 함께 URL이 표시됩니다:
   ```
   https://YOUR_USERNAME.github.io/investment-ai/
   ```

---

## 🌐 **배포 완료 후 확인사항**

### **✅ 체크리스트**
- [ ] 웹사이트가 정상적으로 로드되는가?
- [ ] 대시보드 데이터가 표시되는가?
- [ ] 종목 분석이 작동하는가?
- [ ] 시장 스캐너가 동작하는가?
- [ ] 모바일에서도 잘 보이는가?

### **🔗 API 연결 테스트**
브라우저 개발자 도구(F12)에서 Network 탭을 열고 다음을 확인:

1. **대시보드 API 호출**
   ```
   GET https://ihjyadhayzxfvpgriywz.supabase.co/functions/v1/dashboard?limit=50
   Status: 200 OK
   ```

2. **종목 분석 API 호출**
   ```
   GET https://ihjyadhayzxfvpgriywz.supabase.co/functions/v1/analyze-stock?symbol=AAPL
   Status: 200 OK
   ```

3. **시장 스캐너 API 호출**
   ```
   GET https://ihjyadhayzxfvpgriywz.supabase.co/functions/v1/market-scanner?min_score=60
   Status: 200 OK
   ```

---

## 🛠️ **문제 해결**

### **❌ 404 Page Not Found**
- GitHub Pages가 활성화되었는지 확인
- `index.html` 파일이 루트 디렉토리에 있는지 확인
- 몇 분 기다린 후 다시 시도 (배포 지연)

### **❌ API 호출 오류**
- 브라우저 콘솔에서 CORS 에러 확인
- Supabase API 키가 올바른지 확인
- 네트워크 연결 상태 점검

### **❌ 데이터가 표시되지 않음**
- Supabase 데이터베이스에 데이터가 있는지 확인
- API 응답이 올바른 형식인지 개발자 도구에서 확인

### **❌ 모바일에서 레이아웃 깨짐**
- Bootstrap 5의 반응형 클래스가 적용되었는지 확인
- 뷰포트 메타 태그가 올바른지 확인

---

## 🔄 **업데이트 방법**

### **파일 수정 후 재배포**
1. GitHub 저장소의 파일을 직접 편집하거나
2. 로컬에서 수정 후 git push

### **자동 배포**
GitHub Pages는 main 브랜치에 변경사항이 있을 때 자동으로 재배포됩니다.

---

## 🎯 **고급 설정 (선택사항)**

### **커스텀 도메인 설정**
1. 도메인을 구입 후 CNAME 레코드 설정:
   ```
   CNAME: www -> your-username.github.io
   ```
2. Settings → Pages → Custom domain에 도메인 입력

### **HTTPS 강제 사용**
Settings → Pages → "Enforce HTTPS" 체크

### **GitHub Actions 자동화**
`.github/workflows/deploy.yml` 파일로 배포 자동화 가능

---

## 🎉 **배포 완료!**

축하합니다! 🎊 투자 분석 AI 시스템이 성공적으로 배포되었습니다!

**🌐 최종 결과:**
- ✅ 서버리스 백엔드 (Supabase Edge Functions)
- ✅ 정적 프론트엔드 (GitHub Pages)  
- ✅ 실시간 데이터 (PostgreSQL)
- ✅ 전 세계 CDN 배포
- ✅ 무료 호스팅

**📱 접근 방법:**
- 데스크톱 브라우저
- 모바일 브라우저
- 태블릿
- 전 세계 어디서나 24/7 접근 가능!

---

*Happy Investing! 📈*
