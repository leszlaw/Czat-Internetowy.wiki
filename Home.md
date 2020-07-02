# **Organizacja pracy (git itd..)**

1. Posprzątałem trochę repo - wycofałem zmiany z master i wrzuciłem na osobny branch - istotna sprawa - nigdy nie commitujemy bezpośrednio do mastera (zwykle nawet blokuje się branch polisami)

2. Każde zadanie rozpoczyna się od fetch aktualnego repo z remote i utworzenia własnego brancha:
#<nr_issue>_<krótkie info jakiego taska dotyczy np. z title (z underscore-ami zamiast spacji)>

3. Po zakończeniu taska commit, push na remote i New pull request
(powinien być zlinkowany z issue ręcznie lub keywordem https://help.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue)

4. Przeglądamy, komentujemy, uzupełniamy - jak już wszystko ok, to jest robiony merge do master-a

5. Branch do kolejnego taska generalnie należy startować z master (można wtedy na nim pracować równolegle, jak poprzedni task jest
 jeszcze na przeglądzie i przełączać się lokalnie między branchami).
 Czasem jednak zdarza się, że trzeba skorzystać z poprzedniego taska i startować z jego brancha,
 ale wtedy będzie więcej problemów/kolizji z domerge-owywaniem poprawek z pull request z poprzedniego zadania.

6. Dla większych zmian, jakieś kawałki można częściej sobie commitować i pushować na remote (bez pull requesta) - podobnie jakby trzeba coś skonsultować.
Pull requesty i tak będziemy mergować ze squashem.

7. Wybór IDE - rekomendowany Intellij (może być Community Edition)

8. Wybór JDK - najnowsze 14 np. kompilacja z Adopt lub Correto (nie Oracle-owy Hotspot!)


# ****Notatnik na wkład do przyszłego planu praktyk****

1. Wdrożenie do metodyk zwinnych, Agile Manifesto,  opis wymagań w formie user stories

2. Zasady pracy z git (branche, pull requesty).

3. Inicjalizacja środowiska pracy w Github

3. Start projektu z wykorzystaniem Spring Initializr


# **Miejsce na linki do materiałów**

Praktyczne przykłady, tutoriale

- https://www.baeldung.com/   

Dobre praktyki:

- https://www.merixstudio.com/blog/best-practices-rest-api-development/
- https://chris.beams.io/posts/git-commit/  - w szczególności pkt-y 1 - 6 (odnośnie pkt 7 - w naszym przypadku nie musimy się rozpisywać w body)


Biblioteki:

- https://junit.org/junit5/
- https://github.com/mockito/mockito/wiki
- https://assertj.github.io/doc/

