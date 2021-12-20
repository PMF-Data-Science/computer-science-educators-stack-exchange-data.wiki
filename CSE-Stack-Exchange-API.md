Za dohvaćanje texta odnosno detaljnijeg opisa pitanja potrebno je uključiti parametar "body". Podatke dobijemo zajedno s HTML tagovima pa ih je potrebno
"pročistiti". [Potencijalno rješenje](https://stackoverflow.com/questions/9662346/python-code-to-remove-html-tags-from-a-string):

***
from bs4 import BeautifulSoup <br>
cleantext = BeautifulSoup(raw_html, "lxml").text
***
Question:
*	id		+
* 	title		+
* 	content		+(body)
* 	created_at	+
* 	user_id		+
* 	is_answered	+
* 	views_count	+
* 	votes_count	+
* 	bookmarks_count	?	
* 	answers_count	+	
* 	tags		+
* 	comment_count	+
* 	closed		+
* 	closed_reason	+
***
Answer:
*	id		+
* 	content		+	
* 	created_at	+	
* 	is_accepted	+
* 	votes_count	+
***
Comment:
* 	id		+
* 	content		+
* 	created_at	+
* 	votes_count	+
***
User:
*	id		+
* 	username	+
* 	password	-
* 	age		?
* 	created_at	+
* 	location	+
* 	bookmarks	?
* 	badges		+
* 	questions_count	+
* 	answers_count	+
***
Sve potrebne podatke moguće je dohvatiti pomoću jednog API zahtjeva (Question/ids).
Za detaljnije podakte o user-u je potrebno slati novi zahtjev.	