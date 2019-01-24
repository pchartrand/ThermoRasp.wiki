## La classe d'horaire

Elle représente les températures cibles sous forme de calendrier d'une semaine. Elle fait elle-même usage de la classe d'événement, qui représente un changement de température à un moment déterminé. `read_schedule` et `default_schedule` sont de fonctions qui servent à lire un horaire provenant d'un fichier, et à fournir un horaire par défaut.

```
class Schedule(object):

    def days(self):

    def week(self):

    def weekend(self):

    def wd(self, as_code):

    def weekday(self, as_number):
   
    def add_event(self, weekday, event):

    def print_schedule(self):

    def monday(self):

    def tuesday(self):

    def wednesday(self):

    def thursday(self):

    def friday(self):

    def saturday(self):

    def sunday(self):

    def get_temperature_for(self, a_datetime):


def read_schedule(file):
    

def default_schedule():
    
```