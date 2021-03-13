package com.manoj.test;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.Map.Entry;
import java.util.stream.Collectors;

public class Demo {
	
	public static void main(String[] args) {
		List<Employee> list = new ArrayList<Employee>();
		Employee emp = new Employee();
		Employee emp2 = new Employee();
		Employee emp3 = new Employee();
		emp.setId(1);
		emp2.setId(2);
		emp3.setId(3);
		emp.setDept("finance");
		emp2.setDept("finance");
		emp3.setDept("HR");
		emp.setSalary(1000);
		emp2.setSalary(4000);
		emp3.setSalary(5000);
		
		list.add(emp);
		list.add(emp2);
		list.add(emp3);
		
		
		Map<String, Double> map = list.stream().collect(Collectors.groupingBy(Employee::getDept, Collectors.averagingDouble(Employee:: getSalary)));
		
		System.out.println(map);
	}
}

class Employee{
	
	private int id;
	private double salary;
	private String dept;
	
	
	public int getId() {
		return id;
	}
	public void setId(int id) {
		this.id = id;
	}
	public double getSalary() {
		return salary;
	}
	public void setSalary(double salary) {
		this.salary = salary;
	}
	public String getDept() {
		return dept;
	}
	public void setDept(String dept) {
		this.dept = dept;
	}
	
	
	
}