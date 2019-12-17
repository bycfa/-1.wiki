import java.util.Scanner;

public class SimpleStack {
	
	 public static void main(String[] args) {
		    SimpleStack stack = new SimpleStack();  
		    Scanner scan = new Scanner(System.in);
		    String command = scan.next();		    
		    while(! command.equals("exit")) {
		      switch (command) {
		      case ("push"):
		    	  int n = scan.nextInt();
		          stack.push(n);
		          break;
		      case ("pop"):
		          stack.pop();
		          break;
		      case ("back"):
		    	  stack.back();
		          break;
		      case ("size"):
		    	  stack.size();
		          break;
		      case ("clear"):
		    	  stack.clear();
		          break;   	          
		      }
		      
		      command = scan.next();
		    }	
		    System.out.println("bye");
	 }		 

static class Node {
	int value;
	Node next;
}    
	private Node root;
	private int size = 0;
	
	private void push(int value) {
		Node temp = new Node();	
		temp.value = value;
		if (root == null){
			root = temp;
		} else {			
			Node ptr = root;
			while (ptr.next != null){
				ptr = ptr.next;
			}
			ptr.next = temp;
		}
		size++;
		System.out.println("ok");
		
	}

	public void clear() {
		root = null;
		size = 0;
		System.out.println("ok");
	}

	public void size() {
		System.out.println(size);
	}

	public void back() {
		Node ptr = root;
		if (root == null) {
			System.out.println("error");
		} else {
			while (ptr.next != null) {
				ptr = ptr.next;
			}
			System.out.println(ptr.value);
		}
	}

	public void pop() {
		Node ptr = root;
		Node temp = root;
		if (root == null) {
			System.out.println("error");
		} else {
			while (ptr.next != null) {
				temp = ptr;
				ptr = ptr.next;
			}
			System.out.println(ptr.value);
			ptr = temp;
			ptr.next = null;
			
			if (size > 0) {
				size--;
			} else {
				System.out.println("error");
			}
		}
	}	
}

