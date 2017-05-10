On this page, you will find a list of programming resources on various topics.

# Introduction
QDDT client is the front end of [QDDT](https://github.com/DASISH/QDDT) (Questionnaire Design and Documentation Tool). The QDDT client is implemented with [angular2](https://angular.io/). The QDDT API is a bridge between QDDT client and QDDT backend. The backend is a spring-based Java server.

# Installation
```bash
# Clone or download the QDDT client into a folder.
git clone https://github.com/DASISH/qddt-client.git
# install the project's dependencies
npm install
# watches your files and uses livereload by default
npm start
# prod build
npm run build.prod
```
The two arguments of commandline is api and base. Argument api is used to specify the address of the QDDT backend link. Argument base is used to add a base path before the Angular router. For example,
```bash
npm run build.prod -- --base=/qddt-client/ --api=https://qddt-test.nsd.no/api/
```

# Code style
The code completely follows the requirement of Angular style. It's reached by [codelyzer](https://github.com/mgechev/codelyzer).

# Application Structure
QDDT client uses the [angular2-seed](https://github.com/mgechev/angular2-seed/). The code structure is listed in 
https://github.com/mgechev/angular-seed#directory-structure.

# Components
The core components of QDDT client is in Directory src/client/app/components. The components include author,
autocomplete,
category,
comment,
compare,
concept,
controlconstruct,
github,
instrument,
login,
pagination,
publication,
question,
rational,
responsedomain,
revision,
sequence,
study,
survey,
table,
and topic. Each component has a [modules](https://angular.io/docs/ts/latest/guide/architecture.html#!#modules) which pack all functionality of one component together. However, SharedModule is used if a component is referenced by many modules.

# Testing
Testing is based on karma and jasmine. The testing files end with spec.ts.