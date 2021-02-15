## 제목
여기는 본문

* 리스트 1 
* 리스트 2
 > 여기는 인용문 입니다.
```
public class AuthApp2 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		String id = "egoing";
		String inputID = args[0];
		
		String pass = "1111";
		String pass2 = "2222";
		String inputPass = args[1];
		
		
		System.out.println("HI.");
		
		boolean isRightPass = (inputPass.equals(pass) || inputPass.equals(pass2));
		
		if(inputID.equals(id) && isRightPass)  {
		System.out.println("Master!");
		} else {
			System.out.println("who are you");
		}
	}

}
```