## Add depends if needed
- Add depends in <code>\_\_manifest\_\_.py</code>
```Python
'depends': ['base', 'education_core'], # use depends module name
```

## Create new model class

### Create new model as same name with super class

- Under 'models/<code>education_core</code>' # use depends module name
- Example: /models/education_core/education_application.py

```Python
# -*- coding: utf-8 -*-

from odoo import fields, models, _, api
from odoo.exceptions import ValidationError

class StudentApplication(models.Model):  # same class name with super class
    _inherit = 'education.application'  # same model name with super class
    # modify fields
    sec_lang = fields.Many2one('education.subject', string="Second language",
                               required=False, domain=[('is_language', '=', True)],
                               help="Choose the Second language")
    # add new fields
    nrc_no = fields.Char(string='NRC Number', required=True, help="Enter NRC Number of Student")
```

## Import model

### Create \_\_init\_\_.py if needed 
- Under 'models/<code>education_core</code>' # use depends module name

### Import model
- Example: models/<code>education_core</code>/\_\_init\_\_.py

```Python
from . import education_application # use model file name
```

### Import model folder if needed
- Import model folder in models/\_\_init\_\_.py

```Python
from . import education_core  # use folder name
```

## References
- [Odoo 11 ORM API - Inheritance and extension](https://www.odoo.com/documentation/11.0/reference/orm.html#reference-orm-inheritance)