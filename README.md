import java.util.*;

public class lr {
    
    public static void selectionSort(int[] arr) {
        int n = arr.length;
        for (int i = 0; i < n - 1; i++) {
            int minIndex = i;
            for (int j = i + 1; j < n; j++) {
                if (arr[j] < arr[minIndex]) {
                    minIndex = j;
                }
            }
            int temp = arr[minIndex];
            arr[minIndex] = arr[i];
            arr[i] = temp;
        }
    }
    
    public static void quickSort(int[] arr) {
        quickSort(arr, 0, arr.length - 1);
    }
    
    private static void quickSort(int[] arr, int low, int high) {
        if (low < high) {
            int pi = partition(arr, low, high);
            quickSort(arr, low, pi - 1);
            quickSort(arr, pi + 1, high);
        }
    }
    
    private static int partition(int[] arr, int low, int high) {
        int pivot = arr[high];
        int i = low - 1;
        
        for (int j = low; j < high; j++) {
            if (arr[j] <= pivot) {
                i++;
                int temp = arr[i];
                arr[i] = arr[j];
                arr[j] = temp;
            }
        }
        
        int temp = arr[i + 1];
        arr[i + 1] = arr[high];
        arr[high] = temp;
        
        return i + 1;
    }
    
    public static void cocktailShakerSort(int[] arr) {
        boolean swapped = true;
        int start = 0;
        int end = arr.length;
        
        while (swapped) {
            swapped = false;
            
            for (int i = start; i < end - 1; i++) {
                if (arr[i] > arr[i + 1]) {
                    int temp = arr[i];
                    arr[i] = arr[i + 1];
                    arr[i + 1] = temp;
                    swapped = true;
                }
            }
            
            if (!swapped) break;
            
            swapped = false;
            end--;
            
            for (int i = end - 1; i >= start; i--) {
                if (arr[i] > arr[i + 1]) {
                    int temp = arr[i];
                    arr[i] = arr[i + 1];
                    arr[i + 1] = temp;
                    swapped = true;
                }
            }
            
            start++;
        }
    }
    
    
    public static int[] generateRandomArray(int size) {
        Random random = new Random();
        int[] arr = new int[size];
        for (int i = 0; i < size; i++) {
            arr[i] = random.nextInt(size * 10);
        }
        return arr;
    }
    
    public static int[] generatePartiallySortedArray(int size, double sortedPercentage) {
        int[] arr = generateRandomArray(size);
        Arrays.sort(arr);
        
        Random random = new Random();
        int elementsToShuffle = (int)(size * (1 - sortedPercentage));
        for (int i = 0; i < elementsToShuffle; i++) {
            int idx1 = random.nextInt(size);
            int idx2 = random.nextInt(size);
            int temp = arr[idx1];
            arr[idx1] = arr[idx2];
            arr[idx2] = temp;
        }
        return arr;
    }
    
    public static int[] generateReverseSortedArray(int size) {
        int[] arr = generateRandomArray(size);
        Arrays.sort(arr);
        for (int i = 0; i < size / 2; i++) {
            int temp = arr[i];
            arr[i] = arr[size - 1 - i];
            arr[size - 1 - i] = temp;
        }
        return arr;
    }
    
    public static int[] generateArrayWithDuplicates(int size, double uniquePercentage) {
        Random random = new Random();
        int[] arr = new int[size];
        int uniqueValues = (int)(size * uniquePercentage);
        
        for (int i = 0; i < size; i++) {
            arr[i] = random.nextInt(uniqueValues);
        }
        return arr;
    }
    
    public static int[] generateAlmostSortedArray(int size, double sortedPercentage) {
        return generatePartiallySortedArray(size, sortedPercentage);
    }
    
    public static long measureSortingTime(SortingAlgorithm algorithm, int[] arr) {
        int[] copy = arr.clone();
        
        long startTime = System.nanoTime();
        algorithm.sort(copy);
        long endTime = System.nanoTime();
        
        if (!isSorted(copy)) {
            throw new RuntimeException("Array is not sorted correctly!");
        }
        
        return endTime - startTime;
    }
    
    public static boolean isSorted(int[] arr) {
        for (int i = 0; i < arr.length - 1; i++) {
            if (arr[i] > arr[i + 1]) {
                return false;
            }
        }
        return true;
    }
    
    public interface SortingAlgorithm {
        void sort(int[] arr);
    }
    
    public interface TestArrayGenerator {
        int[] generate(int size);
    }
    public static void runTests() {
        int smallSize = 100;
        int mediumSize = 1000;
        int largeSize = 10000;
        
        Map<String, SortingAlgorithm> algorithms = new LinkedHashMap<>();
        algorithms.put("Selection Sort", lr::selectionSort);
        algorithms.put("Quick Sort", lr::quickSort);
        algorithms.put("Cocktail Shaker Sort", lr::cocktailShakerSort);
        
        Map<String, TestArrayGenerator> testArrays = new LinkedHashMap<>();
        testArrays.put("Random", size -> generateRandomArray(size));
        testArrays.put("75% Sorted", size -> generatePartiallySortedArray(size, 0.75));
        testArrays.put("Reverse Sorted", size -> generateReverseSortedArray(size));
        testArrays.put("10% Unique", size -> generateArrayWithDuplicates(size, 0.1));
        testArrays.put("90% Sorted", size -> generateAlmostSortedArray(size, 0.9));
        
        int runs = 5; 
        
        System.out.println("СРАВНЕНИЕ АЛГОРИТМОВ СОРТИРОВКИ\n");
        
        for (Map.Entry<String, TestArrayGenerator> testEntry : testArrays.entrySet()) {
            String testName = testEntry.getKey();
            TestArrayGenerator generator = testEntry.getValue();
            
            System.out.println("=== " + testName.toUpperCase() + " МАССИВЫ ===");
            
            for (int size : new int[]{smallSize, mediumSize, largeSize}) {
                System.out.println("\nРазмер массива: " + size);
                System.out.println("Алгоритм\t\tЛучшее время (нс)\tСреднее время (нс)");
                System.out.println("--------\t\t-----------------\t------------------");
                
                int[] testArray = generator.generate(size);
                
                for (Map.Entry<String, SortingAlgorithm> algoEntry : algorithms.entrySet()) {
                    String algoName = algoEntry.getKey();
                    SortingAlgorithm algorithm = algoEntry.getValue();
                    
                    long bestTime = Long.MAX_VALUE;
                    long totalTime = 0;
                    
                    for (int i = 0; i < runs; i++) {
                        long time = measureSortingTime(algorithm, testArray);
                        bestTime = Math.min(bestTime, time);
                        totalTime += time;
                    }
                    
                    long averageTime = totalTime / runs;
                    
                    System.out.printf("%-20s\t%,15d\t%,15d\n", 
                                    algoName, bestTime, averageTime);
                }
            }
            System.out.println("\n" + "=".repeat(50) + "\n");
        }
    }
    
    public static void demonstrateSorting() {
        System.out.println("ДЕМОНСТРАЦИЯ РАБОТЫ АЛГОРИТМОВ");
        
        int[] testArray = generateRandomArray(15);
        System.out.println("Исходный массив: " + Arrays.toString(testArray));
        
        int[] array1 = testArray.clone();
        selectionSort(array1);
        System.out.println("Сортировка выбором: " + Arrays.toString(array1));
        
        int[] array2 = testArray.clone();
        quickSort(array2);
        System.out.println("Быстрая сортировка: " + Arrays.toString(array2));
        
        int[] array3 = testArray.clone();
        cocktailShakerSort(array3);
        System.out.println("Сортировка перемешиванием: " + Arrays.toString(array3));
    }
    
    public static void printAnalysis() {
        System.out.println("СРАВНИТЕЛЬНЫЙ АНАЛИЗ");
        System.out.println("""
                
                Выводы:
                1. Сортировка выбором:
                   - Простая реализация
                   - Медленная на больших массивах (O(n²))
                   - Стабильная производительность, но неэффективная
                
                2. Быстрая сортировка:
                   - Очень быстрая на случайных данных (O(n log n) в среднем)
                   - Эффективна на больших массивах
                   - Может деградировать до O(n²) на отсортированных данных
                
                3. Сортировка перемешиванием:
                   - Улучшенная версия пузырьковой сортировки
                   - Эффективна на частично отсортированных данных
                   - Хорошо работает когда элементы почти на своих местах
                
                Рекомендации:
                - Для небольших массивов: подойдет любой алгоритм
                - Для случайных данных: быстрая сортировка
                - Для почти отсортированных данных: сортировка перемешиванием
                - Для обучения: сортировка выбором
                """);
    }
    
    public static void main(String[] args) {
        demonstrateSorting();
        System.out.println();
        
        runTests();
        
        printAnalysis();
    }
}
