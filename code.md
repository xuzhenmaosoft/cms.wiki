public class PythonCall implements UDF10 {
    static HashMap<String,Boolean> m = new HashMap<String,Boolean>();
    static ArrayList al = new ArrayList();
    @Override
    public String call(Object hdfspath, Object localpath,Object syspath, Object modularname,Object modularname1, Object modelfunction, Object predictfunction,Object configdir,Object modeldir, Object feature0) throws Exception{
        if(m.get(localpath) == null){
            //执行一次同步app
            File file = new File(localpath.toString());
            if (file.exists()) {
                boolean b = HdfsUtils.deleteDir(file);
            }
            String[] files = HdfsUtils.getFolder(hdfspath.toString(),localpath.toString());
            m.put(localpath+"",true);
        }
        if(al.size() == 0 && m.get(localpath) != null){
            Jep jep = null;
            jep = new Jep(false);
            jep.eval("import sys");
            jep.eval("sys.argv=['']");
            jep.eval("sys.path.append('" + syspath + "')");
            jep.eval("sys.path.append('" + syspath + "/" + modularname + "')");
            jep.eval("import " + modularname1);
            jep.eval("import " + modularname);
            al.add(jep);

        }
        String pre = null;
        Object o1 = al.get(0);
        Jep jep = (Jep)o1;
        //执行一次加载model
        if(m.get(localpath+"__"+modelfunction) == null  ){
            jep.eval("model = " + modularname + "." + modelfunction + "('" + modeldir + "')");
            m.put(localpath+"__"+modelfunction,true);
        }
        StringBuffer stringBuffer = new StringBuffer();
        WrappedArray feature01 = (WrappedArray) feature0;
        Iterator iterator = feature01.iterator();
        while (iterator.hasNext()){
            Object next = iterator.next();
            stringBuffer.append(","+next);
        }
        String s1 = stringBuffer.toString();
        jep.eval("pre = " + modularname + "." + predictfunction + "('" + configdir + "'" + s1 + ",model)");
        pre =(String)jep.getValue("pre");
        return pre;
    }
}