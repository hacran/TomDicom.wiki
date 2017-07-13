Welcome to the TomDicom wiki!

	public static void main(String[] args) throws IOException {
		// TODO Auto-generated method stub
		// 所依赖的三个jar包 dcm4che-core-3.3.9-SNAPSHOT.jar ，dcm4che-net-3.3.9-SNAPSHOT.jar
		// dcm4che-conf-core-api-3.3.9-SNAPSHOT.jar
		File file = new File("E:\\dcm\\a.dcm");
		DisplayTag d = new DisplayTag(file);
		@SuppressWarnings("static-access")
		Attributes attr1 = d.loadDicomObject(file);
		byte[] bytename = attr1.getBytes(Tag.PatientName);
		byte[] pid = attr1.getBytes(Tag.PatientID);
		byte[] age = attr1.getBytes(Tag.PatientAge);
		byte[] seriesNumber = attr1.getBytes(Tag.SeriesNumber);
		byte[] bytesex = attr1.getBytes(Tag.PatientSex);
		byte[] bybirth = attr1.getBytes(Tag.PatientBirthDate);
		System.out.println("name:" + new String(bytename, "gb18030"));
		System.out.println("sex:" + new String(bytesex, "gb18030"));
	}