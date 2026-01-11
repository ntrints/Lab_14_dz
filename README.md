# Lab_14_dz
Домашняя работа к лабораторной работе №14

# Условия задачи
Вычисление максимального элемента, меньшего заданного занчения а

# Блоксхема
<img width="452" height="3032" alt="flowchart_1768169756647" src="https://github.com/user-attachments/assets/90a9519b-eac2-4b84-ac4e-5b969bbaede2" />

# Реализация программы
```
#define _CRT_SECURE_NO_WARNINGS
#include<stdio.h>
#include<locale.h>
#define N 100


double max_element(double* ptr_array, double a, int n) {
	double max = -10000000000000000;
	for (int i = 0; i < n; i++) {
		if (ptr_array[i] > max && ptr_array[i] < a) {
			max = ptr_array[i];
		}

	}

	return max;
}


double* full_elements(double* ptr_array, int n) {
	double x;
	for (int i = 0; i < n; i++) {
		printf("Введите элемент %d: ", i + 1);
		scanf("%lf", &x);
		ptr_array[i] = x;
	}
	printf("Массив заполнен\n");

	return ptr_array;
}


int main() {

	double array[N];
	int size;
	double a;
	double max;

	setlocale(LC_ALL, "RUS");

	printf("Введите размер массива (не более %d) ", N);
	scanf("%d", &size);
	full_elements(array, size);
	printf("Введите элемент a ");
	scanf("%lf", &a);
	max = max_element(array, a, size);
	printf("Максимальный элемент, меньший a = %lf", max);

	return 0;
}
```
<img width="944" height="460" alt="image" src="https://github.com/user-attachments/assets/9d374961-7053-47c0-a595-3e6b9802468f" />

