# Hospital Management System (OOP)

A small object-oriented model of a hospital in Python: departments hold patients and staff, who share
a `Person` base class.

![Class diagram](HOSPITAL/download.png)

**Team:** [Mohamed Hamada](https://github.com/mohamed-hamada111) and [Mazen Yehia](https://github.com/MrMazen101).
This is a fork of the team repository.

| File | Contents |
|---|---|
| [HOSPITAL/PROJECT.IPYNB](HOSPITAL/PROJECT.IPYNB) | Full project: all classes and a working example |
| [project.ipynb](project.ipynb) | First version of the `Patient` class |

It shows inheritance (`Patient` and `Staff` extend `Person`), method overriding (`Staff.view_info`) and
aggregation (`Hospital` → `Department` → people). To run it, open the notebook and run every cell.
