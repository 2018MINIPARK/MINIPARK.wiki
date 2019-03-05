```java
package com.interpark.batch.ipp.product;

import java.io.BufferedWriter;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileWriter;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Calendar;
import java.util.HashMap;
import java.util.List;

import org.apache.commons.net.ftp.FTP;
import org.apache.commons.net.ftp.FTPClient;
import org.apache.commons.net.ftp.FTPReply;
import org.apache.commons.net.ftp.FTPSClient;

import com.interpark.batch.ipp.product.sql.IppGaonchartJobSQL;
import com.interpark.batch.ipp.util.IppUtil3;
import com.interpark.batch.ipp.util.SFtpUtil;


/**
 * 가온차트 - 시간별 음반 판매량 연동(http://gaonchart.co.kr)
 * 
 * <PRE>
 * 온라인           : LOG_RETAIL_F_CHART_KMC12188_YYYYMMDDHH.txt
 * 소매점(오프라인) : LOG_RETAIL_D_CHART_KMC12188_YYYYMMDDHH.txt
 * 
 * 오프라인 : interp002
 * (SITE_TP - 명동북파크[003], 북라운지_이음하우스[012], 북라운지_카오스[011], 북라운지[010] 이면서 COM_TP = 03[도서], 오프라인 매장 주문번호 2개생겨서 COM_TP 조건 추가)
 * 
 * 데이터 포맷(필드구분은 TAB)
 * 업체부여코드  COMPANY_CD  CHAR(8)     : KMC12188
 * 제품(바)코드	 BARCODE     VARCHAR(50) : CD자체식별코드(바코드)
 * 판매국가      COUNTRY_CD  VARCHAR(3)  : KOR(온,오프라인 고정)
 * 판매지역      REGION_CD   VARCHAR(6)  : 온라인(공란), 명동(우편번호 04537), 한남동(우편번호 04399)
 * 판매수량      SALES_CNT   INT         : 판매수량
 * 반품수량      RETURN_CNT  INT         : 반품수량
 * 시간          SALES_HOUR  CHAR(2)     : 00 ~ 23
 *</PRE>
 *
 * @since 2019.02.26
 * @version 1.0
 * @author 장환호
 */
public class IppJobGaonchart extends IppJobExec { 
    
    private static String MK_FILE_DIR= ""; //TEST
    private static final String ON_LINE_FILE = "LOG_RETAIL_F_CHART_KMC12188_";
    private static final String OFF_LINE_FILE = "LOG_RETAIL_D_CHART_KMC12188_";
    private static final String FTP_SERVER_URL = "ftp.gaonchart.co.kr";
    private static final int PORT = 22;
    private static final String ID = "";
    private static final String PW = "";
    
    public static void main(String args[]) {
        IppJobGaonchart ippJobGaonchart = new IppJobGaonchart();
        boolean isFileMakeSuccess = false;
        isFileMakeSuccess = ippJobGaonchart.execute();
        try {
            if(!isFileMakeSuccess) {
                IppPWrite.PWrite("Ipp Gaonchart FILE MAKE FAIL");
                IppUtil3.sendSmsToAdmin("[IPP] 가온차트 파일 생성 에러 ");
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public boolean execute() {
        boolean result = false;
        long stime = System.currentTimeMillis();
        try {
            // 작업시간 셋팅
            SimpleDateFormat sdf = new SimpleDateFormat("yyyyMMddHH");
            Calendar cal = Calendar.getInstance();
            cal.add(Calendar.MINUTE, -40);      //crontab에 매시 03분 셋팅으로 이전 시간을 구함.
            String strWorkTime = sdf.format(cal.getTime());
            String strWorkDate = strWorkTime.substring(0,8);
            String onLineFileName;
            String offLineFileName;
            List<String> fileNameList = new ArrayList<>();
            
            System.out.println("IPP Gaonchart 파일 생성시작");
            IppPWrite.PWrite("IppJobGaonchart" + " : START : " + Calendar.getInstance().getTime().toString()); 
            
            File fd = new File(MK_FILE_DIR);
            if (fd.exists() == false) fd.mkdirs();
            
            //온라인, 소매점(오프라인) 텍스트 파일 생성
            onLineFileName = ON_LINE_FILE + strWorkTime + ".txt";
            offLineFileName = OFF_LINE_FILE + strWorkTime + ".txt";
            
            System.out.println("ON_LINE_FILE : " + onLineFileName);
            System.out.println("OFF_LINE_FILE :" + offLineFileName);
            
            fileNameList.add(onLineFileName);
            fileNameList.add(offLineFileName);
            
            for(String fileName : fileNameList) {
                String strMkTextFileName = MK_FILE_DIR + fileName;
                result = makeTextFile(strMkTextFileName, strWorkDate, strWorkTime);
                if(result == true) {
                    //uploadFile(MK_FILE_DIR, fileName);
                    uploadFile2(MK_FILE_DIR, fileName);
                } else {
                    System.out.println(fileName + " 파일생성실패");
                }
            }
            
            long etime = System.currentTimeMillis();
            long totTime = (etime - stime) / 1000;
            System.out.println("문서파싱끝");
            System.out.println("파싱시간=" + totTime + "초");
            IppPWrite.PWrite("IppJobGaonchart  : totTime=" + totTime);
            IppPWrite.PWrite("IppJobGaonchart" + " : END : " + Calendar.getInstance().getTime().toString());
            return result;
        } catch (Exception e) {
            e.printStackTrace();
        }
        return result;
    }

    public boolean makeTextFile(String strMkTextFileName, String strWorkDate, String strWorkTime) {
        //TEST
        strWorkDate = "20160101"; strWorkTime = "2016123123";
        
        System.out.println("makeTextFile START");
        System.out.println(strMkTextFileName);
        String strRecord = new String();
        String onfOffLineType = strMkTextFileName.indexOf("F_CHART") != -1 ? "ONLINE" : "OFFLINE";
        int countElement = 0;

        ippPrdSql = IppGaonchartJobSQL.getIppJobSQL(onfOffLineType).toString();
        
        System.out.println("onOffLineType=" + onfOffLineType);
        System.out.println(ippPrdSql);
        System.out.println(strWorkDate);
        System.out.println(strWorkTime);
        
		BufferedWriter bwFiles = null;
        try {
//            getConnection();
            getTestConnection();
            
        	bwFiles = new BufferedWriter(new FileWriter(new File(strMkTextFileName), false));
            
            ptmtProductInfo = con.prepareStatement(ippPrdSql.toString());
            ptmtProductInfo.setObject(1, (Object)strWorkTime);
            ptmtProductInfo.setObject(2, (Object)strWorkDate);
            ptmtProductInfo.setObject(3, (Object)strWorkTime);
            ptmtProductInfo.setObject(4, (Object)strWorkDate);
            ptmtProductInfo.setObject(5, (Object)strWorkTime);
            ptmtProductInfo.setObject(6, (Object)strWorkDate);
            rsProductInfo = ptmtProductInfo.executeQuery();
            
            while (rsProductInfo != null && rsProductInfo.next()) {
                strRecord = rsProductInfo.getString("RECORD");
                
                if (strRecord == null || strRecord.equals("")|| strRecord.equals("company_cd,barcode,country_cd,region_cd,sales_cnt,return_cnt,sales_hour") )
                    continue;
                countElement++;
                // 파일에 기록한다.
                try{
                    bwFiles.write(strRecord + "\n");
                } catch(IOException e){
                	System.out.println("bwFiles.write(strRecord  = " + e.getMessage());
                    e.printStackTrace();
                }
            }
            bwFiles.close();
        } catch (Exception e) {
            System.out.println(e.getMessage());
            try {
            	IppPWrite.PWrite("IppJobGaonchart" + " : Exception : " + e.getMessage());
            } catch(Exception e2) {
            	e.printStackTrace();
            }
            IppUtil3.sendSmsToAdmin("[IPP] 가온차트 데이터 집계 에러 ");
        } finally {
        	try { if(null != bwFiles ) bwFiles.close(); } catch (IOException e) {e.printStackTrace();}
            doDisConnection(con);
            System.out.println("파싱개수=" + countElement + "개");
        }
        System.out.println("makeTextFile END");
        return true;
    }

	public boolean uploadFile(String dir, String fileName){
		boolean result = false;
		boolean isStoreFile = false;
		String local = dir + fileName;
		String remote = fileName;
		//FTPClient ftp = new FTPClient();
		FTPSClient ftp = new FTPSClient();
		InputStream input = null;
		OutputStream output = null;
		
        try {
        	
        	ftp.connect(FTP_SERVER_URL, PORT); //FTP 연결
        	ftp.setSoTimeout(1000 * 20);
        	if(!ftp.login(ID , PW)) {
        	    IppPWrite.PWrite("FTP 로그인 실패");
        		ftp.logout();
        		ftp.disconnect();
                return false;
            }
        	
        	//** 매우중요 ** 방화벽 요청시에 passive 의경우 다른 포트를 사용하기때문에 추가로 방화벽을 오픈해줘야한다. TCP 5500~5700 포트 열어줘야함 
        	ftp.enterLocalPassiveMode();	//한터 반드시 passive 로 해야한다.  
//            ftp.enterLocalActiveMode();	
            
        	int reply = ftp.getReplyCode();
        	System.out.println("reply1 = " + reply);
            //FTPReply stores a set of constants for FTP reply codes.
            if (!FTPReply.isPositiveCompletion(reply)){
            	ftp.logout();
            	ftp.disconnect();
            	System.err.println("FTPReply.isPositiveCompletion failed." + reply);
            	IppPWrite.PWrite("IppJobGaonchart : " + "FTPReply.isPositiveCompletion failed. : " + reply + Calendar.getInstance().getTime().toString());
                return false;
            }
            
            ftp.setFileType(FTP.ASCII_FILE_TYPE);
//            ftp.setFileType(FTP.BINARY_FILE_TYPE);
            input = new FileInputStream(local);
            isStoreFile = ftp.storeFile(remote, input);
            reply = ftp.getReplyCode();
            System.out.println("reply2 = " + reply);
            if(!FTPReply.isPositiveIntermediate(reply)) {
            	System.err.println("reply storeFileStream code" + reply);
            	IppPWrite.PWrite("IppJobGaonchart : " + "reply storeFileStream code" + reply + " : " + Calendar.getInstance().getTime().toString());
                try {  if(null != input){ input.close(); } } catch (Exception e) {}
				try {
					if (null != ftp) {
						ftp.logout();
						ftp.disconnect();
					}
				} catch (Exception e) {
				}
            } else {
            	IppUtil3.sendSmsToAdmin("[IPP] 가온차트 FTP 전송 에러 ");
            }
            
    		// Must call completePendingCommand() to finish command.
    		if(!ftp.completePendingCommand()) {
    		    ftp.logout();
    		    ftp.disconnect();
    		    System.err.println("Hanteo ftp.completePendingCommand() File transfer failed.");
    		    IppPWrite.PWrite("IppJobGaonchart : " + "ftp.completePendingCommand() File transfer failed. : " + Calendar.getInstance().getTime().toString());
    		}
            ftp.noop(); // check that control connection is working OK
            ftp.logout();
            
            System.out.println("Gaonchart 파일: "+fileName+ " Upload 성공") ;
            
            IppPWrite.PWrite("IppJobGaonchart : File=" + fileName + " Upload Success : " + Calendar.getInstance().getTime().toString());
			result = true;
			
        } catch (Exception ex) {
            ex.printStackTrace() ;
            System.out.println(ex.getMessage());
            try {
            	IppPWrite.PWrite("IppJobGaonchart : File Upload Fail - Exception : " + ex.getMessage());
            } catch(Exception ex2) {}
        } finally {
			try {
				if(ftp.isConnected()){
					ftp.logout();
					ftp.disconnect();
				} 
			} catch (Exception e) {}
			try {  if(null != input){ input.close(); } } catch (Exception e) {}
			try {  if(null != output){ output.close(); } } catch (Exception e) {}
        	
		}
		return result;
    }
	
	private void uploadFile2(String dir, String fileName) {
	    HashMap<String, Object> infoMap = new HashMap<>();
	    infoMap.put("id", ID);
	    infoMap.put("pw", PW);
	    infoMap.put("url", FTP_SERVER_URL);
	    infoMap.put("port", PORT);
	    
	    try {
	       if(SFtpUtil.connect(infoMap)) {
	           SFtpUtil.ftpUpload(dir, fileName);
	       } else {
	           System.out.println("sftp connect fail");
	       }
	    } catch(Exception e) {
	        e.printStackTrace();
	    } finally {
	        SFtpUtil.disconnect();
	    }
	    
	}
}


```