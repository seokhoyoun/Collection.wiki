## AscBookTitle
```
package practice3;

import practice2.Book;

public class AscBookTitle implements java.util.Comparator{
	public AscBookTitle(){}
	
	@Override
	public int compare(Object o1, Object o2) {
		//도서명 기준 오름차순 정렬 처리
		int result = 0;
		
		if(o1 instanceof Book && o2 instanceof Book){
			Book b1 = (Book)o1;
			Book b2 = (Book)o2;
			
			result = b1.getTitle().compareTo(b2.getTitle()) > 0 ? 1 : 
				(b1.getTitle().compareTo(b2.getTitle()) < 0 ? -1 : 0);
		}
		return result;
	}

}
```
## BookManagerMap
```
package practice3;

import java.util.*;
import practice2.Book;

public class BookManagerMap {
	private HashMap booksMap;
	
	public BookManagerMap(){
		booksMap = new HashMap();
	}
	
	public BookManagerMap(HashMap map){
		booksMap = new HashMap(map);
	}
	
	public void putBook(Book book){	
		//맵에 객체 추가, 도서번호를 키로 사용함
		booksMap.put(book.getbNo(), book);
	}
	
	public void removeBook(String key){	
		//맵에서 객체 제거
		booksMap.remove(key);
	}
	
	public String searchBook(String bTitle){
		//entrySet() 사용
		//도서명이 일치하는 객체의 도서번호를 리턴
		//도서명이 객체가 맵에 없으면, null 리턴함
		String key = null;
		
		Set mset = booksMap.entrySet();
		Iterator booksIter = mset.iterator();
				
		while(booksIter.hasNext()){
			Map.Entry entry = (Map.Entry)booksIter.next();
			key = (String)entry.getKey();
			Book b = (Book)entry.getValue();
			
			if(b.getTitle().equals(bTitle) == true)	break;
		}
		
		return key;
	}
		
	public void displayAll(){
		//맵정보 모두 출력 : keySet() 사용
		Iterator booksIter = booksMap.keySet().iterator();
		while(booksIter.hasNext()){
			System.out.println(booksMap.get(booksIter.next()));
		}
	}
	
	public Book[] sortedBookMap(){
		// 해당 도서명순으로 오름차순정렬해서 객체배열 리턴함
		List booksList = new ArrayList(booksMap.values());
		booksList.sort(new AscBookTitle());
		
		Book[] bar = new Book[booksList.size()];
		booksList.toArray(bar);
		
		return bar;
	}
	
	public void printBookMap(Book[] br){
		//객체 배열 출력, for each 문 사용
		for(Book b : br)
			System.out.println(b);
	}
	
	public void printBook(String key){
		System.out.println(booksMap.get(key));
	}
}
```
## TestBookManagerMap
```
package practice3;

import java.util.Scanner;

import practice2.Book;
import practice2.BookManager;

public class TestBookManagerMap {

	public static void main(String[] args) {
		// 컬렉션 실습문제 3
		BookManagerMap bMap = new BookManagerMap();
		Scanner sc = new Scanner(System.in);
		int no;

		do {
			System.out.println("\n*** 도서 관리 프로그램(Map 버전) ***\n");
			System.out.println("1. 새 도서 추가");
			System.out.println("2. 도서정보 정렬후 출력");
			System.out.println("3. 도서 삭제");
			System.out.println("4. 도서 검색출력");
			System.out.println("5. 전체 출력");
			System.out.println("6. 끝내기");
			System.out.print("번호 선택 : ");
			no = sc.nextInt();

			switch (no) {
			case 1:
				bMap.putBook(inputBook());
				break;
			case 2:
				bMap.printBookMap(bMap.sortedBookMap());
				break;
			case 3:
				bMap.removeBook(bMap.searchBook(inputBookTitle()));
				break;
			case 4:
				bMap.printBook(bMap.searchBook(inputBookTitle()));
				break;
			case 5:
				bMap.displayAll();
				break;
			case 6:
				System.out.println("도서 관리 프로그램을 종료합니다...");
				System.exit(0);
			default:
				System.out.println("잘못된 번호입니다. 다시 입력하십시오...");
			}
		} while (no != 6);

	}

	private static String inputBookTitle() {
		// 삭제 또는 검색을 위한 도서 타이틀을 키보드로 입력받아 리턴
		System.out.print("도서 제목 : ");
		return new Scanner(System.in).nextLine();
	}

	private static Book inputBook() {
		// Book 객체의 필드값을 키보드로 입력받아 초기화하고 객체 리턴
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