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

## Jest

The mechanism is similar with the Jest test framework, it is contained in the `jest.config.js` file.

| Alias            | Path                                          |
|------------------|-----------------------------------------------|
| `^@components/(.*)$` | `swiss_student_location/src/components/$1`  |
| `^@config/(.*)$`     | `swiss_student_location/src/config/$1`      |
| `^@utils/(.*)$`      | `swiss_student_location/src/utils/$1`       |
| `^@assets/(.*)$`     | `swiss_student_location/src/assets/$1`      |
| `^@pages/(.*)$`      | `swiss_student_location/src/pages/$1`       |

## Example

If you want to test the HomePage contained in `swiss_student_location/src/pages/home.tsx` you need to do this import:
```js
import Home from '@pages/home';
```