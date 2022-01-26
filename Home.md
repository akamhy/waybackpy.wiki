## What is waybackpy?
waybackpy (pronounced way-back-py or way-back-pee) is an open-source python package & command-line tool that interfaces with the Internet Archive's Wayback Machine API.


## Documentation

waybackpy can be used as a python library and a CLI application. Choose one of the following pages based on your requirements.

* [Use as a Python package](https://github.com/akamhy/waybackpy/wiki/Python-package-docs)

* [Use as a Command-line interface tool](https://github.com/akamhy/waybackpy/wiki/CLI-docs)


## Contributor’s Guide
  - Any contributions you make will be under the MIT License.
  - Read [CONTRIBUTING.md](https://github.com/akamhy/waybackpy/blob/master/CONTRIBUTING.md)
  - To lint automatically you can install [black](https://pypi.org/project/black/) and run `black .` on the repository root.
  - You may actually skip writing tests and linting :) I will write them for you!
  - Make sure that your changes pass the testing, read the following section to test your changes.
  - Wayback Machine API ain't much reliable, if your tests fails check if it's really because of your changes.

### Testing

Two easy steps:

1) Create a new virtual environment and install `requirements-dev.txt`.
```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements-dev.txt
```

2) In repository root, run

```bash
pytest
```

You can find the tests [here](https://github.com/akamhy/waybackpy/tree/master/tests).


### Packaging

1. Increment version in `waybackpy/waybackpy/__version__.py`.

2. Create release at <https://github.com/akamhy/waybackpy/releases/new>, fill the incremented version in 'Tag version' and version prepended with 'v' in 'Release Title'.<br>
Fill 'Describe the Release' with changes made and features added. Finally, hit the green 'Publish Release' button. 

3. The workflow at <https://github.com/akamhy/waybackpy/blob/master/.github/workflows/python-publish.yml> will do the rest for you.


## License
waybackpy is released under the [MIT License](https://github.com/akamhy/waybackpy/blob/master/LICENSE).
