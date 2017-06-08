<h1>一、上传</h1>
<h4>上传的表单要求</h4>
<p>、在用户页面中添加上传输入项 （客户端页面操作）</p>
   <p>&lt;input type="file" /&gt;</p>
<p>注意事项：要求</p>
<p>1) 必须为文件上传input 提供name属性，否则文件上传内容不会被表单提交 </p>
<p>2) 表单的提交是post </p>
<p>3) 设置表单的enctype="multipart/-data" 使得文件上传编码 ----- MIME编码格式</p>