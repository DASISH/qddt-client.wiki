

----

On this page, you will find a list of programming resources on various topics.

# Introduction
QDDT client is the front end of [QDDT](https://github.com/DASISH/QDDT) (Questionnaire Design and Documentation Tool). The QDDT client is implemented with [angular6](https://angular.io/). The QDDT API is a bridge between QDDT client and QDDT backend. The backend is a spring-based Java server.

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
QDDT client uses the [angular-cli](https://cli.angular.io/) project setup.

# Components
The core components of QDDT client is in Directory src/. The components include   
├───app  
│   ├───category  
│   ├───category-missing  
│   ├───construct-question  
│   ├───construct-sequence  
│   ├───controlconstruct  
│   ├───core  
│   ├───home  
│   │   ├───concept  
│   │   ├───copysource  
│   │   ├───study  
│   │   ├───survey  
│   │   └───topic  
│   ├───instrument  
│   ├───menu  
│   ├───preview  
│   ├───publication  
│   ├───question  
│   ├───responsedomain  
│   ├───selectors  
│   ├───selectors-dialog  
│   ├───shared  
│   ├───template  
│   └───user  
├───assets  
└───environments  

Each component has a [modules](https://angular.io/docs/ts/latest/guide/architecture.html#!#modules) which pack all functionality of one component together. However, SharedModule is used if a component is referenced by many modules.

# Testing
Testing is based on karma and jasmine. The testing files end with spec.ts.