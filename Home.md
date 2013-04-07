Welcome to the NOP wiki!
````csharp
    /// <summary>
    /// An immutable linked list.
    /// </summary>
    /// <typeparam name="T">The item type of the list.</typeparam>
    public class NOPList<T> : IEnumerable<T>
    {
        private static readonly NOPList<T> _empty = new NOPList<T> (default(T), null);
        private T _first;
        private NOPList<T> _rest;
````