## Create business folder if needed
### Add business folder under <code>models</code>
- 'models/<code>business_name</code>' # use your business name

- Create \_\_init\_\_.py file in business folder
    * Ex) models/attendance/\_\_init\_\_.py

### Import business folder if needed
- Import business folder in models/\_\_init\_\_.py

```Python
from . import business_name  # use business folder name
```

## Create new model under business folder

- Example: /models/attendance/attendance_sheet.py

```python
# -*- coding: utf-8 -*-

from odoo import fields, models, _, api
from odoo.exceptions import ValidationError

class AttendanceSheet(models.Model):
    _name = 'attendances.sheet' # model name, create table named attendance_sheet
    # define fields
    name = fields.Char('Name', help="Attendance sheet name")
```

## Import model

### Import model class
- Example: models/<code>attendance</code>/\_\_init\_\_.py

```Python
from . import attendance_sheet # use your model file name
```
## References
- [Odoo 11 ORM API - Creating Models](https://www.odoo.com/documentation/11.0/reference/orm.html#creating-models)
