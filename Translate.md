# Example with language code ``de`` 

*Instructions for linux systems*

1. Setup the development enviroment: https://github.com/Jean28518/event-management-system#run-manually-development-only
2. ``cd /src/event_management_system``
3. ``python3 manage.py makemessages --locale=de`` (Change here your language code, should generate terminal output)
4. Now you find your .po file under ``src/event_management_system/locale/de/LC_MESSAGES/`` 
5. Edit the .po file with [poedit](https://poedit.net/) and save it.
6. ``python3 manage.py compilemessages``
7. ``python3 manage.py runserver``

## Debugging:
Insert in a ``views.py``:
``
from django.utils.translation import gettext as _
from django.utils.translation import get_language

def email_overview(request):
    print(settings.LOCALE_PATHS)
    print(get_language())
    print(_("Users"))
``