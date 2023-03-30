In this project we have done some configuration to facilitate the management of some mechanisms. This section explains them to facilitate collaboration in our project.

## Babel

This project uses a compilation tool called Babel to facilitate imports. The configuration is defined in the file `config.babel.js`

| Alias            | Path                                    |
|------------------|-----------------------------------------|
| '@components'    | './src/components'                      |
| '@config'        | './src/config'                          |
| '@utils'         | './src/utils'                           |
| '@assets'        | './src/assets'                          |
| '@pages'         | './src/pages'                           |
| '@models'        | './src/models'                          |
| '@services'      | './src/services'                        |

### Example
To import a function or a variable from a file contained in `src` directory:
```shell
config
   ├── example.firebase.tsx
   └── firebase.tsx
```
You need to do this import:
```js
import {auth} from "@config/firebase";
```

## Vitest

The mechanism is similar with the Vitest test framework, it is contained in the `vite.config.js` file.

## Example

If you want to test the HomePage contained in `swiss_student_location/src/pages/home.tsx` you need to do this import:
```js
import RealEstateApi from "@services/ApiService";
```