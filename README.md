<p align="center">
  <img src="docs/assets/images/banner/readme-logo.png" alt="AutomateDV" width="541">
</p>

[![Documentation Status](https://readthedocs.org/projects/automate_dv/badge/?version=latest)](https://automate-dv.readthedocs.io/en/latest/?badge=latest)

# Documentation for [AutomateDV](https://github.com/Datavault-UK/automate-dv)

## Developing

This documentation website is built with [Zensical](https://zensical.org/). 
Site configuration lives in `mkdocs.yml`, which Zensical reads directly.

### Modifying
To update any docs, simply edit the corresponding `.md` files in the `docs/` directory.

### Running locally
- Requires Python 3.14 (as set in the `Pipfile`).
- Ensure that dependencies are installed from the provided `Pipfile` (`pipenv install`).
Note: Ignore the `docs/requirements.txt` file for local development. This dependency file is for automated builders.
- Run `pipenv run zensical serve` from the terminal (or `zensical serve` from inside `pipenv shell`)
- This local website will automatically re-generate itself as you make changes, so no need to close it down.

### Updating dependencies
`docs/requirements.txt` is used by Read the Docs and is generated from `Pipfile.lock`. 
After changing the `Pipfile`, regenerate it with:

```bash
pipenv lock
pipenv requirements > docs/requirements.txt
```