Welcome to the ONLY-TEST wiki!
package org.example.demo3;

#测试使用 

#jinzheng   szkingdom

#金证

import com.opensymphony.xwork2.ActionSupport; 
import org.apache.commons.io.FileUtils; 
import org.apache.struts2.ServletActionContext;  
import java.io.*;  
public class FileUploadAction extends ActionSupport {      private static final long serialVersionUID = 1L;       
private File upload;     
 // 文件类型，为name属性值 + ContentType     private String uploadContentType;   
   // 文件名称，为name属性值 + FileName     private String uploadFileName;      public File getUpload() {         return upload;     }      public void setUpload(File upload) {         this.upload = upload;     }      public String getUploadContentType() {         return uploadContentType;     }      public void setUploadContentType(String uploadContentType) {         this.uploadContentType = uploadContentType;     }      public String getUploadFileName() {         return uploadFileName;     }      public void setUploadFileName(String uploadFileName) {         this.uploadFileName = uploadFileName;     }      public String doUpload() {         String path = ServletActionContext.getServletContext().getRealPath("/")+"upload";         String realPath = path + File.separator +uploadFileName;         System.out.println(realPath);         //System.out.println("D:\\pouo_work\\demo3\\target\\demo3-1.0-SNAPSHOT\\upload\\..\\a.jsp");         try {             FileUtils.copyFile(upload, new File(realPath));         } catch (Exception e) {             e.printStackTrace();         }         return SUCCESS;     }  }