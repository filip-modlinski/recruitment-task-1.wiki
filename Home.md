Welcome to the recruitment-task-1 wiki!

### Zadanie 1
Napisz encję Doctrine, która będzie zawierała poniższe własności oraz fluent setter’y:
* id - autoinkrementowane
* nazwę produktu - obowiązkowy
* nazwę kodową - obowiązkowy
* kod produktu - obowiązkowy - pole walidowane - tylko cyfry
* cenę jednostkową - obowiązkowy
* opis produktu - opcjonalny
* kategorię - z encji categories

### Zadanie 2
Napisz formularz w Symfony3 (FormType), który będzie prezentował powyższe dane.

### Zadanie 3
Napisz widok (Twig) dla tego formularza.

### Zadanie 4
Dokończ poniższą implementację akcji kontrolera do obsługi powyższej encji i formularza:

<pre>/**
* @Route
* @param Request $request
* @return
*/
public function newAction(Request $request)
{

}</pre>

### Zadanie 5
Mając poniższy schemat ERD:
<br>
![Schemat ERD](https://i.imgur.com/UO0cL3i.png)
<br>
Napisz zapytania SQL:

**a)** wybierz tytuły wszystkich filmów polskojęzycznych z kategorii o nazwie ‘komedia’

SELECT `film`.`title` FROM `movies`.`film` JOIN `movies`.`language` ON `film`.`original_language_id` = `language`.`language_id` JOIN `movies`.`film_category` ON `film`.`film_id` = `film_category`.`film_id` JOIN `movies`.`category` ON `film_category`.`category_id` = `category`.`category_id` WHERE `category`.`name` = 'komedia' AND `language`.`name` = 'polski';

**b)** wybierz imię i nazwisko wszystkich różnych aktorów, którzy zagrali w filmach opublikowanych w
2019 roku

SELECT `actor`.`first_name`, `actor`.`last_name` FROM `movies`.`actor` JOIN `movies`.`film_actor` ON `actor`.`actor_id` = `film_actor`.`actor_id` JOIN `movies`.`film` ON `film_actor`.`film_id` = `film`.`film_id` WHERE `film`.`release_year` = 2019 GROUP BY `actor`.`actor_id`;

**c)** wybierz imię i nazwisko aktorów, którzy nie zagrali w ani jednym filmie w 2019 roku

SELECT `actor1`.`first_name`, `actor1`.`last_name` FROM `movies`.`actor` AS `actor1` WHERE 2019 NOT IN (SELECT `film`.`release_year` FROM `movies`.`actor` AS `actor2` JOIN `movies`.`film_actor` ON `actor2`.`actor_id` = `film_actor`.`actor_id` JOIN `movies`.`film` ON `film_actor`.`film_id` = `film`.`film_id` WHERE `actor1`.`actor_id` = `actor2`.`actor_id`);

**d)** wybierz aktorów, którzy zagrali co najmniej 5 razy w filmach z kategorii komedia lub dramat

SELECT `actor1`.`first_name`, `actor1`.`last_name` FROM `movies`.`actor` AS `actor1` WHERE 5 <= (SELECT COUNT(DISTINCT `film`.`film_id`) FROM `movies`.`actor` AS `actor2` JOIN `movies`.`film_actor` ON `actor2`.`actor_id` = `film_actor`.`actor_id` JOIN `movies`.`film` ON `film_actor`.`film_id` = `film`.`film_id` JOIN `movies`.`film_category` ON `film`.`film_id` = `film_category`.`film_id` JOIN `movies`.`category` ON `film_category`.`category_id` = `category`.`category_id` WHERE `category`.`name` IN ('komedia', 'dramat') AND `actor1`.`actor_id` = `actor2`.`actor_id`);

**e)** przygotuj podsumowanie zawierające filmy polskojęzyczne opublikowane w 2019 roku z
podziałem na kategorie. Podsumowanie powinno zawierać: nazwę kategorii, liczbę filmów z
danej kategorii, średnią ocenę filmów z danej kategorii.

SELECT `category`.`name`, COUNT(`film`.`film_id`) AS `cnt`, AVG(`film`.`rating`) AS `avg_rating` FROM `movies`.`film` JOIN `movies`.`language` ON `film`.`original_language_id` = `language`.`language_id` JOIN `movies`.`film_category` ON `film`.`film_id` = `film_category`.`film_id` JOIN `movies`.`category` ON `film_category`.`category_id` = `category`.`category_id` WHERE `language`.`name` = 'polski' AND `film`.`release_year` = 2019 GROUP BY `category`.`name`;

**f)** * przygotuj zestawienie, które będzie zawierać dane najlepiej ocenianego filmu w danym roku.
Zestawienie powinno zawierać rok publikacji, tytuł najlepszego filmu oraz ocenę.

SELECT `film1`.`release_year`, `film1`.`title`, `film1`.`rating` FROM `movies`.`film` AS `film1` WHERE `film1`.`rating` = (SELECT MAX(`film2`.`rating`) FROM `movies`.`film` AS `film2` WHERE `film1`.`release_year` = `film2`.`release_year`);

### Zadanie 6
Dla powyższego schematu stwórz encje oraz przygotuj repozytorium z metodami zwracającymi
powyższe dane z wykorzystaniem Doctrine.