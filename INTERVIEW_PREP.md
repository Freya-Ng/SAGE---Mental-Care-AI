# Cau hoi on phong van - Du an SAGE Mental Care AI

---

## A. TONG QUAN DU AN

1. Ban hay gioi thieu tong quan ve du an SAGE? Du an giai quyet van de gi?
2. Vai tro cua ban trong du an la gi? Ban phu trach nhung phan nao?
3. Du an phuc vu doi tuong nguoi dung nao? Co may loai nguoi dung?
4. Quy trinh lam viec cua team nhu the nao? (Agile, Scrum, ...)
5. Du an co bao nhieu thanh vien? Phan cong cong viec ra sao?

---

## B. KIEN TRUC HE THONG

6. Kien truc tong the cua he thong nhu the nao? Frontend va backend giao tiep voi nhau bang cach nao?
7. Tai sao chon FastAPI cho backend thay vi Flask hay Django?
8. Tai sao chon React cho frontend? Co dung TypeScript khong?
9. He thong co nhung service/module chinh nao? Chung tuong tac voi nhau ra sao?
10. Ban da thiet ke database nhu the nao? Dung loai database gi va tai sao?
11. He thong co ho tro real-time khong? Neu co thi su dung cong nghe gi? (WebSocket, Socket.io)

---

## C. TINH NANG AI / CHATBOT

12. Chatbot AI hoat dong nhu the nao? Pipeline xu ly mot tin nhan tu nguoi dung di qua nhung buoc nao?
13. Ban da tich hop nhung model AI nao? (OpenAI, Gemini, ...) Tai sao chon chung?
14. RAG (Retrieval-Augmented Generation) la gi? Ban da ap dung RAG nhu the nao trong du an?
15. ChromaDB duoc su dung de lam gi? Tai sao chon vector database?
16. Chain-of-Thought Engine hoat dong nhu the nao? No giup gi cho chat luong response?
17. He thong tinh confidence score cho cau tra loi nhu the nao?
18. He thong xu ly context (ngu canh hoi thoai) nhu the nao de tra loi chinh xac hon?

---

## D. AN TOAN VA PHAT HIEN KHUNG HOANG (CRISIS DETECTION)

19. He thong phat hien khung hoang (crisis detection) hoat dong nhu the nao?
20. Ban da dung nhung ky thuat gi de phat hien y dinh tu hai cua nguoi dung? (regex, ML, semantic similarity)
21. Khi phat hien khung hoang, he thong xu ly nhu the nao? Hien thi gi cho nguoi dung?
22. Safety Compliance Layer lam nhiem vu gi? No kiem tra nhung gi truoc khi tra response cho nguoi dung?
23. Cac muc do an toan (Safety Level) duoc phan loai nhu the nao?

---

## E. BAO MAT VA TUAN THU (SECURITY & COMPLIANCE)

24. Du an co tuan thu tieu chuan nao ve bao mat du lieu y te khong? (HIPAA, ...)
25. Ban da su dung nhung bien phap bao mat nao? (ma hoa du lieu, JWT, rate limiting, ...)
26. He thong xac thuc (authentication) hoat dong nhu the nao?
27. Input validation duoc thuc hien nhu the nao de chong injection?
28. He thong audit log hoat dong nhu the nao? Tai sao can audit log trong ung dung y te?
29. Du lieu nhay cam cua benh nhan duoc ma hoa va bao ve nhu the nao?

---

## F. FRONTEND

30. Cau truc frontend duoc to chuc nhu the nao?
31. Quan ly state bang cach nao? Tai sao khong dung Redux?
32. He thong co ho tro PWA (Progressive Web App) khong? Lam the nao de hoat dong offline?
33. Giao dien chat ho tro nhung tinh nang gi? (text, voice, hinh anh, ...)
34. Ban da lam dashboard theo doi tien trinh benh nhan nhu the nao? Dung thu vien bieu do gi?
35. He thong onboarding cho nguoi dung moi hoat dong ra sao?
36. Giao dien co responsive khong? Ban toi uu cho mobile nhu the nao?

---

## G. BACKEND VA API

37. Cac API endpoint chinh cua he thong la gi?
38. Middleware trong he thong lam nhung gi? (rate limit, validation, security headers, logging)
39. He thong xu ly loi (error handling) nhu the nao?
40. He thong monitoring va health check hoat dong ra sao?
41. Ban da thiet ke he thong feedback va RLHF nhu the nao?

---

## H. DATABASE VA DU LIEU

42. Mo hinh du lieu (data model) chinh cua he thong gom nhung gi?
43. Ban da dung ORM nao? Tai sao chon no?
44. He thong migration database hoat dong nhu the nao?
45. Ban da dung caching o dau va nhu the nao de tang hieu suat?

---

## I. TICH HOP ENTERPRISE

46. He thong tich hop EHR (Electronic Health Record) nhu the nao? Chuan FHIR la gi?
47. SSO integration hoat dong nhu the nao?
48. API Gateway duoc thiet ke ra sao?

---

## J. TESTING VA DEPLOYMENT

49. Ban da viet test nhu the nao? Co nhung loai test nao? (unit, integration, e2e)
50. He thong duoc deploy nhu the nao? Co dung Docker khong?
51. CI/CD pipeline hoat dong ra sao?

---

## K. CAU HOI VE THACH THUC VA KINH NGHIEM

52. Kho khan lon nhat ban gap trong du an la gi? Ban da giai quyet nhu the nao?
53. Neu lam lai tu dau, ban se thay doi dieu gi?
54. Ban da hoc duoc gi tu du an nay?
55. Co tinh nang nao ban tu hao nhat? Tai sao?
56. He thong co diem yeu gi can cai thien?

---

## GOI Y TRA LOI

Khi tra loi, hay theo cau truc **STAR**:
- **Situation**: Boi canh / van de gap phai
- **Task**: Nhiem vu cua ban la gi
- **Action**: Ban da lam gi cu the
- **Result**: Ket qua dat duoc

Vi du: "Trong du an, toi phu trach xay dung module crisis detection. Van de la can phat hien chinh xac y dinh tu hai cua nguoi dung de cung cap ho tro khan cap kip thoi. Toi da ket hop regex pattern matching voi ML-based semantic similarity de tang do chinh xac. Ket qua la he thong co the phat hien duoc ca nhung cau noi gian tiep ve y dinh tu hai."
