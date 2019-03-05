```java
package com.interpark.batch.ipp.util;

import java.io.File;
import java.io.FileInputStream;
import java.io.IOException;
import java.util.Map;

import com.jcraft.jsch.Channel;
import com.jcraft.jsch.ChannelSftp;
import com.jcraft.jsch.JSch;
import com.jcraft.jsch.JSchException;
import com.jcraft.jsch.Session;

/**
 * SFTPUtil
 * 
 * @author 장환호
 * @since 2019.03.05
 */
public class SFtpUtil {

    private static Session session = null;
    private static Channel channel = null;
    private static ChannelSftp channelSftp = null;
    
    private SFtpUtil() {
        throw new AssertionError();
    }
    
    public static boolean connect(Map<String, Object> infoMap) throws JSchException {
        System.out.println(infoMap);
        
        JSch jsch = new JSch();
        session = jsch.getSession((String) infoMap.get("id"), (String) infoMap.get("url"), (int) infoMap.get("port"));
        session.setConfig("StrictHostKeyChecking", "no"); //호스트 정보 검사 안함
        session.setPassword((String) infoMap.get("pw")); 
        session.connect();
        
        channel = session.openChannel("sftp");
        channel.connect();
        channelSftp = (ChannelSftp) channel;
        
        if(channel.isConnected()) { return true;}
        else { return false;}
    }
    
    public static void disconnect() {
        if(session.isConnected()) {
            channelSftp.disconnect();
            channel.disconnect();
            session.disconnect();
            System.out.println("diconnect end");
        }
    }
    
    public static void ftpUpload(String dir, String fileName) {
        FileInputStream fis = null;
        try {
            channelSftp.cd(dir);
            File file = new File(fileName);
            fis = new FileInputStream(file);
            channelSftp.put(fis, file.getName());
        } catch(Exception e) {
            e.printStackTrace();
        } finally {
            try {
                fis.close();
            } catch(IOException ioe) {
                ioe.printStackTrace();
            }
        }
    }
}
```