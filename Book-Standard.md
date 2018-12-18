## AscCategoty // Descending 생략*
```
package practice2;

public class AscCategory 
	implements java.util.Comparator{
	public AscCategory(){}
	
	@Override
	public int compare(Object o1, Object o2) {
		// 카테고리순 오름차순 정렬
		int result = 0;
		if(o1 instanceof Book 
				&& o2 instanceof Book){
			Book b1 = (Book)o1;
			Book b2 = (Book)o2;
			
			result = (b1.getCategory() > b2.getCategory())? 1 : 
				((b1.getCategory() == b2.getCategory())? 0 : -1);
		}
		
		return result;		
	}

}
```
## Book
```
package practice2;

public class Book implements java.io.Serializable {
	private static final long serialVersionUID = 777L;

	private String bNo;
	private int category;
	private String title;
	private String author;
	
	public Book() {}

	public Book(String bNo, int category, String title, String author) {
		super();
		this.bNo = bNo;
		this.category = category;
		this.title = title;
		this.author = author;
	}

	public String getbNo() {
		return bNo;
	}

	public void setbNo(String bNo) {
		this.bNo = bNo;
	}

	public int getCategory() {
		return category;
	}

	public void setCategory(int category) {
		this.category = category;
	}

	public String getTitle() {
		return title;
	}

	public void setTitle(String title) {
		this.title = title;
	}

	public String getAuthor() {
		return author;
	}

	public void setAuthor(String author) {
		this.author = author;
	}
	
	@Override
	public String toString() {
		return this.bNo + ", " + this.category + ", " + this.title + ", " + this.author;
	}
	
}
```
## BookManager
```
package practice2;

import java.util.*;

public class BookManager {
	private ArrayList<Book> bookList;
	
	public BookManager(){
		bookList = new ArrayList<Book>();
	}
	
	public BookManager(ArrayList<Book> bookList){
		this.bookList = new ArrayList<Book>(bookList);
	}

	public void addBook(Book book) {
		//리스트에 객체 추가
		bookList.add(book);
	}

	public Book[] sortedBookList() {
		// 해당 카테고리순 오름차순정렬해서 객체배열 리턴함
		bookList.sort(new AscCategory());
		Book[] bar = new Book[bookList.size()];
		bookList.toArray(bar);
		return bar;
	}

	public void printBookList(Book[] books) {
		//객체 배열 출력, for each 문 사용
		for(Book b : books)
			System.out.println(b);
	}

	public void deleteBook(int index) {
		//리스트에서 객체 제거
		bookList.remove(index);
	}

	public int searchBook(String bookTitle) {
		//도서명이 일치하는 객체를 찾아 해당 인덱스를 리턴
		//도서명이 일치하는 객체가 리스트에 없으면, -1 리턴함
		int result = -1;
		
		for(int i = 0; i < bookList.size(); i++){
			if(bookList.get(i).getTitle().equals(bookTitle) == true){
				result = i;
				break;
			}
		}
		
		return result;
	}

	public void displayAll() {
		//목록정보 모두 출력
		for(int i = 0; i < bookList.size(); i++)
			System.out.println(bookList.get(i));
	}

	public void printBook(int index) {
		//인덱스 위치의 객체의 정보를 출력함
		System.out.println(bookList.get(index));
	}
}
```
## TestBookManager
```
package practice2;

import java.util.*;

public class TestBookManager {

	public static void main(String[] args) {
		// 컬렉션 실습문제 2
		BookManager bManager = new BookManager();
		Scanner sc = new Scanner(System.in);
		int no;
		
		do{
			System.out.println("\n*** 도서 관리 프로그램 ***\n");
			System.out.println("1. 새 도서 추가");
			System.out.println("2. 도서정보 정렬후 출력");
			System.out.println("3. 도서 삭제");
			System.out.println("4. 도서 검색출력");
			System.out.println("5. 전체 출력");
			System.out.println("6. 끝내기");
			System.out.print("번호 선택 : ");
			no = sc.nextInt();
			
			switch(no){
			case 1:	bManager.addBook(inputBook());	break;
			case 2:	bManager.printBookList(bManager.sortedBookList());	break;
			case 3:	bManager.deleteBook(bManager.searchBook(inputBookTitle()));	break;
			case 4:	bManager.printBook(bManager.searchBook(inputBookTitle()));	break;
			case 5:	bManager.displayAll();	break;
			case 6:	System.out.println("도서 관리 프로그램을 종료합니다...");
					System.exit(0);
			default:	System.out.println("잘못된 번호입니다. 다시 입력하십시오...");
			}
		}while(no != 6);

	}

	private static String inputBookTitle() {
		//삭제 또는 검색을 위한 도서 타이틀을 키보드로 입력받아 리턴
		System.out.print("도서 제목 : ");
		return new Scanner(System.in).nextLine();
	}

	public static Book inputBook() {
		//Book 객체의 필드값을 키보드로 입력받아 초기화하고 객체 리턴
		Scanner sc = new Scanner(System.in);
		
		System.out.print("도서번호 : ");
		String no = sc.next();
		System.out.print("도서분류코드(1.인문/2.자연과학/3.의료/4.기타) 번호 : ");
		int category = sc.nextInt();
		System.out.print("도서 제목 : ");
		sc.nextLine();
		String title = sc.nextLine();
		System.out.print("저자 : ");
		String author = sc.next();
		
		return new Book(no, category, title, author);
	}

}
```