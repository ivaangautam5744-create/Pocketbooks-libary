POCKET BOOKS - MY SERVER LIBRARY (GitHub par)

1. Folder structure (GitHub repo me):
     catalog.json        <- books ki list
     books/              <- txt ya pdf files
     covers/             <- cover images (jpg/png), optional

2. catalog.json ka format:
   {
     "books": [
       {
         "id": "godan",                 (har book ka alag chhota naam, english letters/numbers)
         "title": "गोदान",
         "author": "मुंशी प्रेमचंद",
         "lang": "hi",                  (hi ya en)
         "cat": "hi",                   (optional: category, neeche dekhein)
         "cover": "covers/godan.jpg",   (optional)
         "file": "books/godan.pdf",     (txt ya pdf)
         "type": "pdf"                  (pdf likhein agar PDF hai, txt ke liye likhna zaroori nahi)
       }
     ]
   }
   Category codes: tr=Popular, hi=Hindi, cmx=Comics, hist=History, pol=Politics, eco=Economics,
   geo=Geography, sci=Science, phi=Philosophy, fic=Novels, kid=Children, poe=Poetry, bio=Biography,
   adv=Adventure, mys=Mystery, rel=Religion

3. App me link kaise dein:
   GitHub me catalog.json kholkar "Raw" dabayein. Link aisa hoga:
   https://raw.githubusercontent.com/USERNAME/REPO/main/catalog.json
   App -> Settings -> sabse neeche "My server library" -> link paste -> "Save and load".
   Books Home page par "My server library" me dikhengi.

4. Zaroori baatein:
   - Repo PUBLIC rakhein (private repo ka link app nahi khol payega).
   - Sirf wahi books daalein jinka aapko haq hai ya jo public domain hain. Public domain har desh me alag ho sakta hai.
   - GitHub par ek file 100 MB se chhoti honi chahiye; repo 1 GB tak theek rehta hai.
   - Nayi book daalne ke baad app dobara kholein ya Settings me "Save and load" dabayein.
