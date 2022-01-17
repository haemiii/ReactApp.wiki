## 20220117 공부 내용
*React/Express

  <h4>0. package.json 설정</h4>

     npm init

  <h4>1. 설치</h4>
      <h5>1-1. Express 설치</h5>

    npm install express
    
    <h5>1-2. express-react-views 설치</h5>

    npm install express-react-views

     <h5>1-3. react, react-dom 설치</h5>

    npm install react react-dom

  <h4>2. server 설정</h4>
    <h5>2-1. server폴더 생성 </h5>
    <h5>2-2. server.js 생성 후 설정</h5>
    
    import express from "express";
    
    const app = express(); //서버 구축
    const PORT = 4000;
    
    app.set("views", __dirname + "/views");
    app.set("view engine", "jsx");
    app.engine("jsx", react_view.createEngine());
    
    app.listen(PORT , ()=>console.log(`Hi! This is ${PORT} port!`);


   -> 오류 발생!
    
    app.set("views", __dirname + "/views");
                 ^
    ReferenceError: __dirname is not defined in ES module scope

   -> 해결 방법(추가 하기)
    
    import path from "path";
    import { fileURLToPath } from "url";

    const __filename = fileURLToPath(import.meta.url);
    const __dirname = path.dirname(__filename);

     <h5>2-3. 오류 수정 후 server.js</h5>
        
    import express from "express";
    import react_view from "express-react-views";
    
    import path from "path";
    import { fileURLToPath } from "url";

    const __filename = fileURLToPath(import.meta.url);
    const __dirname = path.dirname(__filename);

    const PORT = 5000;

    const app = express();

    app.set("views", __dirname + "/views");
    app.set("view engine", "jsx");
    app.engine("jsx", react_view.createEngine());

    app.listen(PORT, () => console.log(`Hi! This is ${PORT} port!`));
