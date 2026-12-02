# AKZ.ro — varianta simplă (index.html în rădăcină), cu poze multiple

În rădăcina repository-ului GitHub trebuie să apară exact:
- index.html
- netlify.toml
- package.json
- folderul netlify (conține folderul functions, cu login.mjs, products.mjs și img.mjs)

Dacă încarci din browser pe calculator: trage în GitHub fișierele ȘI folderul `netlify` întreg (nu doar fișierele din el).

În Netlify, Site configuration -> Environment variables:
- ADMIN_PASSWORD = parola ta de admin (lungă)
- SESSION_SECRET = text aleator de 40+ caractere
apoi Deploys -> Trigger deploy -> Deploy site.

Emailul și numărul de WhatsApp pentru comenzi se schimbă în index.html (ORDER_EMAIL, WHATSAPP_NUMBER).

## Poze multiple pe produs (nou)
- Fiecare produs poate avea până la 3 poze, încărcate din admin (câmpul „Poze”, poți selecta mai multe deodată).
- Pozele NU mai stau în lista de produse, ci separat, servite prin funcția img.mjs la adrese de forma
  /api/img/xxxxxxxx — de aceea produsele rămân mici și rapide, indiferent câte poze ai.
- Pe card se vede prima poză; dacă produsul are mai multe, apare un marcaj „📷 2” / „📷 3” — click pe poză deschide
  toate pozele produsului, una sub alta.
- Dacă un produs nu are nicio poză încărcată, se arată pictograma aleasă (ca până acum).
