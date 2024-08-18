## * Create tsconfig.json
> \> tsc --init

## * Install react
> \> npm install react react-dom create-react-app

## * Install type definition files
> \> npm install @types/jquery

## * Install Prettier
> \> npm install prettier

After install Prettier, add the .prettierrc which has below.
>{
    "semi": true,
    "trailingComma": "none",
    "singleQuote": true,
    "printWidth": 80
}

Then write below in scripts of package.json

>"scripts": {
  "prettier-format": "prettier --config .prettierrc './**/*.ts' --write"
}

Then execute below.
> \> npm run prettier-format




