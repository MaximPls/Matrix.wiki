Функция заполнения матрицы ******setArray()****** принимает на
вход два аргумента: адрес указателя (arr) и размер
матрицы (rank).
``` haxe
int** setArray(int** &arr, int &rank)
{
	int menu = 0;

	if (arr != nullptr)
	{
		for (int i = 0; i < rank; i++)
		{
			delete[] arr[i];
		}

		delete[] arr;
	}
	do
	{
		printf("Введите ранг матрицы \n >> ");
		rank = correctInput();
	} while (rank < 2 || rank > 20);

	arr = new int*[rank];

	for (int i = 0; i < rank; i++)
	{
		arr[i] = new int[rank]();
	}

	printf("Матрица %dX%d \n", rank, rank);

	do
	{
		printf("  1- Заполнить массив вручную           \n");
		printf("  2- Заполнить массив случайными числами\n >> ");
		menu = correctInput();
	} while (menu < 1 || menu > 2);

	switch (menu)
	{

	case 1:

		for (int i = 0; i < rank; i++)
		{
			for (int j = 0; j < rank; j++)
			{
				do
				{
					printf("Введите (%d; %d) элемент\n >>", i + 1, j + 1);
					arr[i][j] = correctInput();
				} while ((arr[i][j] < INT_MIN) or (arr[i][j] > INT_MAX));
			}
		}
		break;

	case 2:

		for (int i = 0; i < rank; i++)
		{
			for (int j = 0; j < rank; j++)
			{
				arr[i][j] = (rand() % 1001) - (rand() % 401);
			}
		}
		break;
	}

	for (int i = 0; i < rank; i++)
	{
		printf("\n");
		for (int j = 0; j < rank; j++)
		{
			printf(" [%4.1d] ", arr[i][j]);
		}
	}

	return arr;
}
