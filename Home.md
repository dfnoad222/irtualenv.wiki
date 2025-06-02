Welcome to the irtualenv wiki!
import sys

# أضف مسار مجلد المشروع إلى مسار بايثون
path = '/home/sahergerges/saher_gerges_site'
if path not in sys.path:
    sys.path.insert(0, path)

# أضف مسار مجلد src الذي يحتوي على main.py
path_src = '/home/sahergerges/saher_gerges_site/src'
if path_src not in sys.path:
    sys.path.insert(0, path_src)

# استورد كائن التطبيق الرئيسي (app) من ملف main.py
from main import app as application
